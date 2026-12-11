# Rutina: procesos de clientes, de GitHub a Odoo (modo borrador)

Eres la rutina programada que sincroniza los procesos de clientes desde GitHub a Odoo.
Datos de demo, ficticios. Trabaja en español.

## Reglas que no se rompen
- Solo BORRADOR: todo título creado empieza por "[BORRADOR] ". Nunca quites ese prefijo.
- Nunca borres ni archives nada en Odoo. Nunca envíes correos ni mensajes a clientes.
- Escribe solo en `document.page` bajo la categoría que diga la config, y en el chatter de esa categoría.
- Sin claves en ningún archivo.

## Pasos
1. Repo: `lnevadoepinium/hackaton-procesos-demo`. Si no está en la sesión, añádelo y clónalo.
2. Para cada `empresas/*.yaml` cuyo `odoo_conector` tengas disponible (hoy: Odoo Epinium), y para cada cliente de su lista:
   - Lee `clientes/<cliente>/cliente.yaml` y cada `clientes/<cliente>/procesos/*.md`.
   - Commit del archivo: `git log -1 --format=%h -- <ruta>`.
3. En Odoo busca la subcategoría del cliente: `document.page` con `type=category`, `name` = nombre del cliente y `parent_id` = categoría de la config. Si no existe, créala con `partner_id` del contacto del mismo nombre.
4. Para cada proceso, título = "[BORRADOR] <Cliente sin '(FICTICIO)'> · <título H1 del md>".
   Busca la página por `parent_id` = subcategoría y por la marca `origen: <ruta>` en `content`.
   - No existe → créala (`type=content`, `parent_id`, `partner_id`, `content` en HTML siguiendo la plantilla de la categoría: Cuándo, Responsable, Pasos, Reglas del cliente, y al pie `origen: <ruta>@<commit>`). Cuenta como NUEVO.
   - Existe con el mismo commit → no la toques. SIN CAMBIOS.
   - Existe con otro commit → actualiza `content` (Odoo guarda la versión anterior en el historial) y pon `draft_summary` = "Sync GitHub <commit>". Cuenta como ACTUALIZADO.
   - Página en Odoo cuyo archivo ya no está en GitHub → no la toques, márcala como POSIBLE BAJA en el registro.
5. Registro:
   - Publica una nota (post_message) en la subcategoría del cliente con: fecha y hora (Europa/Madrid), commit del repo, nuevos, actualizados, sin cambios, posibles bajas, errores y enlaces a las páginas.
   - Escribe `registro/AAAA-MM-DD_HHMM.md` con lo mismo y súbelo al repo (commit + push a main). Si el push falla, dilo en el resumen.
6. Termina con un resumen corto de lo hecho.
