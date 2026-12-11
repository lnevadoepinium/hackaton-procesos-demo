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
