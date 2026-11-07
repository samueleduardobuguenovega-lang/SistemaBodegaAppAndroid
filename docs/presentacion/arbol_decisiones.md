# Árbol de decisiones del usuario — Bodega Express

Leyenda: `[OK]` implementado y verificado · `[FALTA]` hueco de flujo · `[OTRO]`
queda a un integrante distinto (no tocar). Rama de la persona de Create+Read en
negrita.

```text
Abre la app
│
├─ Pantalla de login ────────────────────────────────────── [OK] (guía indirecta)
│   ├─ Sin cuenta → tarjeta con credenciales de prueba ──── [OK]
│   ├─ Usuario/clave incorrectos → mensaje de error ─────── [OK] (PBKDF2, no texto plano)
│   └─ Credenciales válidas →
│
├─ PANEL PRINCIPAL (según rol: Admin / Operador / Vendedor)
│   ├─ usuarios sin permiso NO ven tarjetas que no les ──── [OK] (AccesoModulo/Permisos)
│   └─ tarjetas de menú con icono + texto guía ──────────── [OK]
│
└─ **GESTIÓN DE PRODUCTOS** (Create + Read, tu parte) ────── [OK]
    │
    ├─ CATÁLOGO (Read, RF-04)
    │   ├─ lista con tarjetas: nombre, SKU, categoría, [OK]
    │   │   proveedor, precio, píldora de stock semáforo
    │   ├─ vacío por primera vez → estado vacío con [OK]
    │   │   icono y texto "no hay productos"
    │   ├─ hero con conteo en vivo [OK]
    │   └─ [FALTA] no se ve un producto deshabilitado
    │       (baja lógica = RF-08 del compañero 2): el
    │       catálogo solo lista activos, así que NADIE puede
    │       re-habilitar → flujo muerto (ver decisión abajo)
    │
    ├─ BUSCAR (RF-05) [OK: nombre o SKU en vivo, DiffUtil]
    │   ├─ hay coincidencias → refresco animado
    │   ├─ no hay coincidencias → estado vacío [OK]
    │   │   └─ [FALTA/FUTURO] botón "Crear «texto»" para crear
    │   │       directo desde búsqueda sin resultado
    │   └─ [FALTA] no muestra "N resultados" (feedback al filtrar)
    │
    ├─ FAB "+" → ALTA de producto (Create, RF-03)
    │   ├─ SKU vacío → se genera automático al guardar [OK]
    │   │   └─ [FALTA] hint no lo anticipa: el usuario no lo
    │   │       sabe hasta que ocurre ("deje vacío para que se
    │   │       genere automáticamente")
    │   ├─ nombre obligatorio [OK], precio/stock >= 0 [OK], [OK]
    │   ├─ categoría obligatoria, spinner poblado desde Categoría [OK]
    │   │   └─ [FALTA] sin categorías el aviso llega recién al Guardar
    │   ├─ código de barras único cuando se informa [OK]
    │   ├─ stock inicial asentado como entrada auditada [OK]
    │   └─ ERROR índice único SKU/barras → mensaje y no [OK]
    │       guarda (nada queda a medias)
    │
    ├─ TOCAR TARJETA → DETALLE/EDICIÓN (Update, RF-07 del compañero 2)
    │   ├─ datos editables + historial + registrar movimiento [OK]
    │   ├─ deshabilitar (baja lógica, RF-08) [OK]
    │   └─ re-habilitar ────────────────────────────── [FALTA] (nadie lo ofrece)
    │
    └─ [OTRO] entradas y salidas de bodega (CU-04/05), [Compañero 3]
        informe e exportación (CU-06, 4), [Compañero 4]
        cámara y Google Maps (CU-07/08) [Compañero 5],
        cuenta y roles [Compañero 1 = login/panel ya pulido]
```

## Huecos concretos detectados (solo mi parte Create+Read)

1. **Crítico — flujo muerto de re-habilitación.** Un producto deshabilitado
   desaparece del catálogo y de la búsqueda, así que nadie puede volver a
   activarlo. Decide el grupo quién lo entrega; el trozo que toca al catálogo
   (muestre tarjetas grises con filtro "Inactivos" o un toggle) es de la parte
   de Read. Sin esto el RF-08 queda a medias como flujo de negocio.
2. **Conteo de resultados de la búsqueda** ("N coincidencias") — feedback
   barato y muy visible en demo.
3. **Hint del SKU**: anticipar que dejarse vacío lo genera automáticamente (una
   guía indirecta más, coherente con lo pedido hoy para login/panel).
4. **Aviso temprano de "sin categorías"**: hoy el bloqueo por falta de
   categorías aparece al guardar; mejor un banner en el formulario o en el
   catálogo que salte directo a Categorías (trabajo conjunto con quien hace
   ese módulo).
5. [FUTURO, no spec] Botón "Crear..." desde la búsqueda vacía; ordenar catálogo
   por stock/precio; cámara (CU-07) — quedan como "pruebas pendientes" para el
   indicador [I6] del guion, no como deuda de spec.

## Fuera de mi parte (no tocar)

- RF-15/16/17/18 (entradas y salidas), CU-06 informe, CU-07 cámara, CU-08 maps,
  y login/usuarios (ya queda pulido y es la base compartida).
