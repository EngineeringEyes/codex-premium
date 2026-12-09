# CLAUDE.md

## Plugin contexto-guard

`plugins/contexto-guard/` avisa al llegar al 70 % de contexto (`/contexto`, `/permitir-compactar`). Los % se calculan sobre una ventana efectiva de 400k, aunque el panel muestre 1M, para avisar antes de que la conversación se compacte. Está activado para este repositorio en `.claude/settings.json`; su README explica cómo instalarlo en otras sesiones.
