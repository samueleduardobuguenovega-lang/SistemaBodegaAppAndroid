# Guion individual: Create + Read (RF-03, RF-04, RF-05)

Presentación individual de máximo 10 minutos, mismo producto compartido
(`SistemaBodegaAppAndroid`), demuestrando la propia función con la app abierta.
Los 7 indicadores de la escala de valoración (7 pts c/u, corte 34) están
identificados con [I1]...[I7].

## Láminas y tiempos

### 1. Portada (20 s)
Nombre + "Función: Registrar y consultar productos (Create y Read)".

### 2. Contexto y objetivos — 1 min [I1] [I2]
- Problema: bodega sin control de inventario (stock equivocado, productos perdidos).
- Objetivo: app Android con SQLite para gestionar productos, entradas, salidas e informes.
- Beneficios: stock siempre correcto, historial auditable, catálogo buscable.
- Meta concreta: "un producto se registra en menos de 30 segundos y queda buscable al instante".

### 3. Descripción general y tecnologí­as — 1,5 min [I3]
- Java + Android Studio, SQLite nativo (`SQLiteOpenHelper`), Material Design.
- 4 módulos (los 4 integrantes): gestión de productos (LA MÍA), entradas y salidas, informes, administración.
- Esquema de BD: tablas `ROL`, `USUARIO`, `CATEGORIA`, `PROVEEDOR`, `PRODUCTO`, `MOVIMIENTO`; claves foráneas activadas (`setForeignKeyConstraintsEnabled(true)`).

### 4. Mi módulo: pantallas — 1 min [I3] [I4]
- Listado del catálogo con búsqueda en vivo y estado vacío.
- Formulario de alta/edición unificado: SKU, código de barras, nombre, descripción,
  categoría, unidad de medida, precios, stock inicial y stock mínimo.

### 5. La conexión y el SQL por detrás — 2,5 min [I5] LÁMINA CLAVE
Mostrar en pantalla (o código + SQLite resultante si no hay demo):

- Conexión: clase `DatabaseHelper extends SQLiteOpenHelper`, versión 6.
- **Create** (`ProductoDao.insertProducto`):
  ```sql
  INSERT INTO PRODUCTO (sku_codigo, codigo_barras, nombre, descripcion,
      precio_costo, precio_venta, stock_minimo, id_categoria, id_proveedor, activo)
  VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, 1)
  ```
- El stock inicial NO va en ese INSERT: se asienta como `MOVIMIENTO` de entrada
  dentro de la misma transacción (`actualizarStock`), así queda auditable.
- **Read** (`getAllProductos` / `buscarProductos`):
  ```sql
  SELECT p.*, c.nombre, pr.razon_social
    FROM PRODUCTO p LEFT JOIN CATEGORIA c ON ...
   LEFT JOIN PROVEEDOR pr ON ...
   WHERE p.activo = 1 AND (nombre LIKE ? OR sku LIKE ?)
   ORDER BY nombre
  ```
- Manejo de errores (pide "gestión de posibles errores de conexión"): el UNIQUE
  de `sku_codigo` y `codigo_barras` protege la integridad; `SQLiteConstraintException`
  se traduce a mensaje ("El SKU ya existe"), ninguna operación deja la BD a medias,
  y las consultas corren en un executor fuera del hilo principal.

### 6. Demo — 2 min [I5]
1. Login con usuario demo (ver `DatabaseHelper.insertInitialSeedData`).
2. Alta de producto: nombre + categoría + unidad; SKU vacío → se genera automático.
3. Volver al catálogo: aparece (LiveData refresca sin recargar).
4. Buscar por fragmento del nombre y por SKU.
5. Volver a registrar con el mismo código de barras → mensaje "El código de barras ya
   está asociado a otro producto" y NO guarda.

### 7. Nuevas funcionalidades añadidas — 1 min [I4]
- Código de barras y unidad de medida incorporados al alta (migración v6, idempotente:
  los datos de versiones anteriores sobreviven).
- Búsqueda en vivo carácter a carácter por nombre o SKU.
- SKU generado automáticamente si el usuario no lo informa.

### 8. Pruebas pendientes y plan — 1 min [I6]
- Pendiente: leer códigos con la cámara (CU-07, SHOULD), informe con filtros avanzados (CU-06),
  exportación a PDF/Excel (RF-23, COULD).
- Optimizar: paginar el listado si el catálogo crece.
- Plan: módulos de los otros integrantes + integración y pruebas finales.

### 9. Cierre — 1 min [I7]
- Aprendizajes: migraciones idempotentes, UNIQUE para garantizar integridad,
  buscar y listar fuera del hilo principal.
- Trazabilidad de cada existencia en el historial de movimientos.
- Repositorio: URL de GitHub; agradecer al equipo y al docente.

## Preguntas probables de la defensa
- ¿Por qué el stock inicial es un movimiento y no un campo? → auditabilidad (traçabilidad de cada existencia).
- ¿Qué pasa si dos productos tienen el mismo código de barras? → imposible: UNIQUE + validación previa con mensaje.
- ¿Qué ocurre si la BD está en versión 5? → `onUpgrade` ejecuta solo la v6: `ALTER TABLE ADD COLUMN` si falta.
