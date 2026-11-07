# Plan de segunda vuelta — flujos muertos, elementos sin propósito y fallos estructurales

Fuente: auditoría de 13 hallazgos (docs de sesión). Orden: fase/dueño/commit.

## FASE 0 — TU PARTE (Create+Read), antes de hacer merge con el grupo

1. **Transacción del alta con stock inicial** [C-alta #1] — BLOCKER, el propio
   documento del ramo exige "el movimiento y la actualización del stock se
   ejecutan como una única transacción".
   - Nuevo método `ProductoDao.insertarProductoConStockInicial(producto,
     stockInicial, usuario, idProveedor)` que ejecute insert + movimiento
     dentro de un mismo `beginTransaction/try/setTransactionSuccessful/
     endTransaction`; si el movimiento falla, el insert se revierte.
   - `guardarAlta` deja de ignorar el boolean de retorno: mensaje de error
     real si la transacción falla.
   - Test: uno que encole con la fuente (patrón del repo: aserción de texto)
     garantizando llamada única en transacción.
2. **Guard de permiso en ProductoFormActivity** [#3forms] — alta/edición por
   intent directo entra sin permiso; aplica el mismo patrón de
   CategoriasActivity (`AccesoModulo.permitido(PRODUCTOS)` o editar si no
   tiene PRODUCTOS, redirigir a login).
3. **Búsqueda con LIMIT** [#render] — `LIKE '%…%'` sin límite degrada igual
   al catálogo; LIMIT 200 + aviso en la UI suaviza con 3 líneas de SQL.
4. **Fecha de movimientos en ISO-8601 UTC** [#fecha-texto] — cambia
   `SimpleDateFormat(FORMATO_FECHA)` por ISO UTC antes de que datos con otro
   locale mezclen el historial (migrar formato viejo → sortable).
5. **Limpieza sin propósito** [#recursos] — borrar `ic_tag`, strings muertos
   (`title_login`, `subtitle_login`, `msg_nombre_sku_requerido`), consumir
   `default_credentials_notice` o borrarla; mensaje hardcodeado de móvil a
   string real.

## FASE 1 — DE OTROS INTEGRANTES (toca a ellos, avisarles)

- **#2 + #4 Sesión**: rechequeo del usuario en cada `onCreate` de activity
  (activo=1 y rol vigente: re-consulta por id, no prefs); invalidar sesión al
  desactivar/borrar/cambiar rol. (Compañero 1.)
- **#6 Borrado de propia cuenta**: bloquear eliminación de sí mismo; historial
  de movimientos referencia `usuario` por texto: mantener USERS por id en el
  schema nuevo. (Compañero 1.)
- **#7 Seed/permiso sin CATEGORIAS**: rol con PRODUCTOS se queda sin alta
  posible. Decisión: seed `General`, aviso con salto a Categorías, o dar
  CATEGORIAS al rol del seed. (Compañero 1.)
- **#10 `getProductosStockBajo` sin llamador**: usarla en el informe (CU-06,
  Compañero 4) → es la alerta de reposición que el documento pide: sin decir
  telepáticamente en el informe.
- **#11 CATEGORIA.activo siempre 1**: exponer deshabilitar categoría o
  quitar la rama muerta. (Compañero 1.)

## FASE 2 — DECISIONES CONJUNTAS DEL GRUPO (próxima reunión)

- **#5 MOVIMIENTOS sin consumidor**: el casillero de permiso existe pero no
  controla nada (un Vendedor sin MOVIMIENTOS mueve stock por el formulario de
  productos). Decidir: un gate del diálogo con `AccesoModulo(MOVIMIENTOS)` en
  el formulario ( Compound con Fase 0.2) o eliminar el casillero.
- **Flujo muerto de re-habilitación de productos**: quién entrega
  catálogo con "Inactivos" (Comp. 2 + tu Read) y de qué forma.
- **#8 cuando el catálogo crece**: índices (`CREATE INDEX IF NOT EXISTS` sku,
  codigo_barras, movimientos.producto_id) + paginación real. Fase 0.3 es la
  paliativo demo; índices son 1 archivo y cero riesgo (van con Fase 0 si
  quieres).
- **#13 Documentos desincronizados**: fija una regla de trabajo para los 5:
  cualquier cambio de comportamiento actualiza su javadoc/strings en el mismo
  commit.

## Orden recomendado para presentar

1. Fase 0 completa (tuya) → merge al grupo con el commit de v6 + Expressive +
   arranque guiado.
2. Fase 1 repartida 1 archivo/1 persona.
3. Fase 2 en la reunión, con el árbol de decisiones como guía.

## Sin proponerse acá

Nada: hallazgos de UI/estética ya quedaron resueltos en la primera vuelta
(Expressive + guías). La cámara (CU-07) y maps (CU-08) siguen como SHOULD del
documento, no como deuda.
