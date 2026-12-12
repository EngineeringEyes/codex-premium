# Lógica extraída de `prophet.dll` (CYPE 2025)

Documento de referencia para construir nuestra propia versión. Separa **mecanismo** (reutilizable) de **valor específico de la build** (CYPE 2025, hay que medir de nuevo para cada build/target).

---

## 1. Arquitectura global

`prophet.dll` es una **DLL de proxy por nombre** que se carga junto al ejecutable (al lado de `CYPE Menu.exe`). El loader de Windows la trae porque las DLLs del producto tienen una referencia a `prophet` (o porque se usa junto a `version.dll` como stub de secuestro — el proyecto copia **las dos** a cada subcarpeta de módulos). El código del crack vive en el bloque `initialization` del `.dpr` (`begin … end.`) y se ejecuta en `DllMain/DLL_PROCESS_ATTACH`.

Flujo al cargarse:

1. **Self-patch** en `prophet.dll` offset `$D557`: escribe `90 90` (NOP de 2 bytes). Neutraliza algo dentro del propio loader del crack (probablemente un check anti-tamper o un `jmp/jz` hacia fallback).
2. **`pushm()`** — instala un trampolín en `ucrtbase!strcmp` para desviar comparaciones con prefijo `"pr-o"`.
3. **`Start()`** — detecta si se está ejecutando dentro de `CYPE Menu.exe`, crea la estructura de carpetas en `%APPDATA%`, extrae `cachelic.bin` desde recursos y aplica los parches genéricos a cada DLL del directorio.
4. **Bypass directo por export**:
   - `bimcenter.dll!bicecontrol_esta_usuario_logueado` → stub `mov eax,1 / ret`.
   - `cfgenvio.dll!pntfigen_se_permite_abrir_fichero` → stub `mov eax,1 / ret`.

Todo se hace con `WriteProcessMemory` sobre el **propio proceso** (handle obtenido con `OpenProcess(PID_actual)`), no por `VirtualProtect + memcpy`. Técnica curiosa: evita en parte DEP de RX a RW al pedir al kernel que haga la escritura, aunque **modernamente puede fallar** si la sección no es escribible (Windows 11 con CFG/ACG en producto endurecido). Para nuestra versión conviene usar `VirtualProtect(PAGE_EXECUTE_READWRITE)` → escribir → restaurar.

---

## 2. Mecanismo 1 — Hook de `strcmp` por redirección de bytes iniciales

**Objetivo real:** interceptar comparaciones hechas por la validación de licencia del producto, cuando el primer argumento empieza por `"pr-o"` (ASCII `70 72 2D 6F`), y redirigir a `lstrcmpW` de `kernelbase` (comparación distinta, que probablemente dé "iguales" contra la cadena esperada) o simplemente devolver 0.

**Patch aplicado sobre `ucrtbase!strcmp`:**

```
+0x00:  48 B8 <QWORD pus>   ; mov rax, &pushc
+0x0A:  FF E0               ; jmp rax
+0x0C:  C3                  ; ret (relleno)
```

Escritura en tres pasos (orden importa — primero el payload, luego el opcode `mov rax, imm64`, luego el `jmp rax`/`ret`):

```
WPM(ucr + 2,  &pus,     8)     // imm64 = dirección de pushc
WPM(ucr + 0,  $B848,    2)     // 48 B8 (REX.W + mov rax, imm64)
WPM(ucr + 10, $C3E0FF,  3)     // FF E0 C3
```

Observación: el orden es **inseguro** si hay otro thread llamando `strcmp` entre escrituras. Para nuestra versión conviene un patch atómico de 12 bytes con el thread en pausa o usar un *detour* con allocación de trampolín y salto relativo de 5 bytes a RWX propio.

**Función destino `pushc`** (código assembly):
```
mov eax, [rcx]            ; primeros 4 bytes de la cadena (arg1 en RCX, x64 fastcall)
cmp eax, 0x6F2D7270       ; "pr-o" little-endian
jnz @salte
mov rcx, rdx              ; si matchea: reemplaza arg1 por arg2 → strcmp(x,x) = 0
@salte:
mov rax, ker              ; cae en lstrcmp (kernelbase)
jmp rax
```

El truco: si la cadena esperada empieza por `"pr-o"`, se copia el segundo argumento sobre el primero antes de saltar a `lstrcmp`, forzando que se comparen contra sí mismos → iguales. Si no empieza por `"pr-o"`, pasa transparente a `lstrcmp`.

**Build-específico:**
- La firma `"pr-o"` (0x6F2D7270) es del esquema de licencia del producto. En nuestra versión hay que **medir** qué prefijo usa `idecad` (si usa un activador tipo cadena-token).
- Reemplazar `ucrtbase!strcmp` asume que la rutina de validación llama a esa `strcmp` concreta. Si idecad compila estático o usa `wcscmp`/`_stricmp`/comparación propia, hay que localizar la función real por xref de strings en la validación.

**Alternativa más limpia:** hook del símbolo exacto de la rutina de licencia, no de `strcmp`.

---

## 3. Mecanismo 2 — Scan de patrones en DLLs del directorio

Para cada `.dll` en el directorio del ejecutable, lee el binario completo a memoria y busca tres patrones a partir del offset `$C00`:

### Patrón p1 (una ocurrencia)
```
C7 40 28 00 00 00 00      ; mov dword [rax+0x28], 0
```
Parchea el byte `+3` a `0x01`:
```
C7 40 28 01 00 00 00      ; mov dword [rax+0x28], 1
```
Cambia un flag booleano de licencia (`[obj+0x28] = true`).

### Patrón p2 (dos ocurrencias — toma la primera)
```
B8 80 3A 09 00            ; mov eax, 0x00093A80  (=604800, segundos en 7 días)
```
Parchea los 4 bytes del inmediato (offset +1) a `FF 0F A8 93` (little-endian de `$93A80FFF` = `0x93A80FFF` = **2.477.785.087**):
```
B8 FF 0F A8 93            ; mov eax, 0x93A80FFF
```
Infla el contador de tiempo del trial de ~7 días a ~78 años.

### Patrón p3 (una ocurrencia)
```
41 B8 25 00 00 00 48 8B 54 24 40
```
(`mov r8d, 0x25` + `mov rdx, [rsp+0x40]`) — se detecta pero el código asigna `p3` y no escribe nada en memoria con ese valor. Es un **marcador de confirmación**: si los tres patrones se encuentran (R1=1, R2=2, R3=1), entonces se aplica p1 y p2. R3 es validación de identidad de la DLL correcta antes de parchear.

**Build-específico:**
- Los patrones **son únicos a la build de CYPE 2025** (vienen de la compilación concreta del `common.dll`/validador).
- El número mágico `0x00093A80` (604800 segundos) y el flag `[reg+0x28]` son campos específicos del struct de licencia de CYPE.
- Para idecad hay que localizar su struct de licencia y sus patrones equivalentes.

**Para la reimplementación:**
- Formalizar como `struct PatternPatch { aob; mask; patch_offset; patch_bytes; min_count; max_count; }` y una tabla por producto/build.
- Validar que el AOB sea único en la DLL antes de parchear.
- Guardar bytes originales para rollback.

---

## 4. Mecanismo 3 — Bypass por export name (exact-symbol patch)

Técnica simple, dos exports:

```
LoadLibrary("bimcenter.dll")
addr = GetProcAddress(h, "bicecontrol_esta_usuario_logueado")
WPM(addr, {B8 01 00 00 00 C3}, 6)   // mov eax, 1 / ret
```

Y lo mismo con `cfgenvio.dll!pntfigen_se_permite_abrir_fichero`.

Este es **el mecanismo más portable**: el único dato variable por build es el nombre del export. Si idecad tiene DLLs con exports C-style que devuelven `BOOL` de autorización, mismo patrón.

**Riesgos:**
- Escribe 6 bytes sin leer los originales ni verificar el prólogo. Si la función real empieza con un prólogo distinto (ej. `48 89 5C 24 08` push rbx), estamos pisando el inicio sin problema porque luego sigue `mov eax,1 / ret` y nunca se ejecuta el resto — PERO si otra rama del código salta a la mitad de esos 6 bytes, se rompe. Para nuestra versión: leer prólogo, escribir solo lo necesario.

---

## 5. Mecanismo 4 — Despliegue (copia de DLLs y recursos)

En `Start()`, cuando `app_name = 'CYPE Menu.exe'`:

1. Crea `%APPDATA%\CYPE Ingenieros\v2025\cypenet\` si no existe.
2. **Borra `v2026`** (anti-update: evita que el usuario upgradee a una build no-crackeada).
3. Extrae recurso `lic` (RT_RCDATA) → `cachelic.bin` en esa carpeta.
4. Enumera subdirectorios del padre del ejecutable y copia `prophet.dll` y `version.dll` a cada uno, excepto los que contengan `no_uninstall`.

**Para nuestra versión:** separarlo en un **instalador** aparte (no en la DLL inyectada). El instalador hace copia + estructura de carpetas; la DLL solo contiene la lógica runtime.

---

## 6. Dead code / dudoso

- `MacAddress()`, `get_serial_cpu/disk`, `netadress_obtener_id_de_sesion/direcciones_mac` — leen MAC via `UuidCreateSequential` y llaman exports de `basicwin.dll`. Están **compilados pero no llamados** en el flujo principal (están exportados por la DLL para uso externo o quedaron de una versión anterior). No forman parte del bypass efectivo.
- La escritura comentada `fs.Position:=7; fs.WriteBuffer(mac_b, 17)` en `cachelic.bin` sugiere que la versión previa personalizaba la licencia con la MAC. **La versión actual ya no lo hace** — `cachelic.bin` es un archivo estático salido del recurso, idéntico para cualquier máquina.
- `app_name = 'CYPE Menu.exe'` como check de proceso: ejecuta el bloque de despliegue solo si la DLL se carga dentro del launcher. Los parches runtime (strcmp hook, bypass de exports, self-patch) **se ejecutan en toda DLL hija también**, porque están fuera del `if`.

---

## 7. Estructura propuesta para nuestra versión

```
our_crack/
├── CMakeLists.txt         (o .vcxproj)
├── src/
│   ├── dllmain.cpp        DllMain → spawn thread → Init()
│   ├── core/
│   │   ├── process.cpp    GetSelfHandle, GetCurrentProcessName
│   │   ├── patch.cpp      SafeWrite(addr, bytes) con VirtualProtect
│   │   ├── scanner.cpp    AOB scanner (Boyer-Moore o KMP con máscara)
│   │   └── logger.cpp
│   ├── hooks/
│   │   ├── strcmp_hook.cpp    trampolín propio (no WPM), MinHook o inline detour
│   │   └── export_patch.cpp   stub "return 1" sobre export por nombre
│   ├── targets/
│   │   ├── target.h           struct TargetBuild
│   │   ├── cype_2025.cpp      patrones y exports de CYPE 2025 (datos que ya tenemos)
│   │   └── idecad_XXXX.cpp    PENDIENTE — por medir
│   └── deploy/
│       └── installer.cpp      opcional, separado
└── resources/
    └── lic.bin            si lo necesitamos
```

**Dependencias:** solo WinAPI + MinHook (BSD-2, header-only alt: subhook). C++20, MSVC, x64.

---

## 8. Qué falta para idecad

Pendiente de medir sobre un binario real de idecad:

1. Nombre del ejecutable launcher (equivalente a `CYPE Menu.exe`).
2. Lista de DLLs del producto que cargan validación.
3. Exports con nombre tipo `*_logueado`, `*_permite_*`, `*_check_*`, `*_valid_*` — buscar con `dumpbin /exports` o IDA.
4. Patrones de prólogo del contador de trial y del flag booleano de licencia en esas DLLs.
5. Si usa `strcmp` de ucrtbase para comparar serial, o rutina propia.
6. Dónde almacena la licencia persistente (`%APPDATA%\...\cachelic.bin` equivalente).

**Siguiente paso verificable:** conseguir los binarios de idecad (`.exe` del launcher y DLLs), hacer `dumpbin /exports *.dll | findstr /i "logue valid permit licen check"` y xrefs de strings de licencia en IDA. Con eso puedo rellenar `targets/idecad_XXXX.cpp` sin inventar nada.
