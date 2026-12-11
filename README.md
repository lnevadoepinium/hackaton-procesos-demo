# Procesos de clientes (demo hackathon)

Datos 100 % ficticios. Estructura que lee la rutina:

- `empresas/<empresa>.yaml`: configuración de cada empresa (sin claves).
- `clientes/<cliente>/cliente.yaml`: ficha del cliente.
- `clientes/<cliente>/procesos/*.md`: un proceso por archivo.

## Varias empresas: cada una vuelca en su propio Odoo

Lo que ve una empresa no lo ve otra. Se comparte la receta, no los datos.

| Pieza | Dónde vive | Quién la ve |
|---|---|---|
| Receta (`rutina/PROMPT.md`, plantilla) | Este repo, sin datos de clientes | Todas las empresas |
| Procesos de sus clientes | Un repo privado por empresa (`procesos-<empresa>`) | Solo esa empresa |
| Rutina programada | Cuenta de Claude de alguien de esa empresa, con su conector de Odoo | Solo esa empresa |
| Páginas `[BORRADOR]` | El Odoo de esa empresa | Solo esa empresa |

### Cómo se suma Roicos o Datali (10 minutos)

1. Crear su repo privado `procesos-<empresa>` copiando esta estructura (`empresas/`, `clientes/`, `rutina/`, `registro/`).
2. Poner en `empresas/<empresa>.yaml` el nombre de su conector de Odoo y sus clientes.
3. Instalar la app de Claude en GitHub solo en ese repo.
4. Crear la categoría de procesos en su Odoo y la rutina programada en su cuenta, apuntando a su repo.

Ninguna rutina tiene el conector ni el repo de otra empresa, así que el aislamiento viene de serie.

## Entrada automática de clientes de otra empresa (sin pasos manuales)

1. En el repo de Roicos, cada cliente que se quiere compartir lleva `compartir_con: [epinium]` en su `cliente.yaml`. Es la única decisión humana, y se toma una vez por cliente.
2. Una GitHub Action en el repo de Roicos ([plantilla](plantillas/github-actions/sync-clientes-compartidos.yml)) copia en cada push solo esos clientes a un **repo buzón** de Epinium (`procesos-entrada-roicos`), con su `HISTORIAL.md`. La primera vez se lanza a mano y copia todo el histórico.
3. La rutina de Epinium lee sus repos y sus buzones y crea o actualiza las páginas [BORRADOR] en su Odoo.

Aislamiento: el token de Roicos solo puede escribir en el buzón, Epinium solo ve los clientes marcados y un cliente que se deja de compartir se retira solo.

Demo en este repo: `simulacion/repo-roicos` hace de repo de Roicos y `.github/workflows/sync-demo.yml` hace la copia.
