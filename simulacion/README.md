# Simulación del repo de Roicos

Esta carpeta hace de repo de Roicos para la demo. En la vida real es otro repo, de otra organización.
- `bodega-ficticia-roicos` tiene `compartir_con: [epinium]` → se copia sola a `clientes/`.
- `cliente-privado-roicos` no lo tiene → nunca sale de aquí.
La Action `.github/workflows/sync-demo.yml` hace la copia en cada push. La de verdad, entre repos, está en `plantillas/github-actions/`.
