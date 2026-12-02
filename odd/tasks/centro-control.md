# Centro de control — pestaña Gráficos en Informes

Pedido (2026-12-02): «al tema del informe agrégale un apartado de gráficos, hoy,
semana, mes, semestre, año, con gráficos de lo que más se vende, que no vende, y
varias categorías y filtros útiles, que sea un real centro de control».

## Alcance

| # | Unidad | Estado |
|---|--------|--------|
| T1 | PeriodoPanel: ventanas móviles de 1/7/30/180/365 días | [x] |
| T2 | PanelDao: cinco consultas agregadas (ventas, inventario, top, categorías, sin ventas) | [x] |
| T3 | GraficoBarras: vista propia con Canvas, sin dependencias | [x] |
| T4 | Tercera pestaña «Gráficos» con chips de periodo, filtro de categoría, KPIs y tres gráficos | [x] |
| T5 | Tests: PanelGraficosTest (8 casos) + escáner con una sola acción de registro | [x] |
| T6 | README y strings alineados | [x] |

## Decisiones

- **Ventanas móviles** (Semana = últimos 7 días) y no semanas de calendario: el
  dueño mira lo que pasó los últimos días, y un domingo la vista de semana no
  queda vacía.
- **Cinco consultas** en SQL con `GROUP BY` en vez de traer movimientos al
  teléfono: la base agrupa más rápido de lo que Java recorre.
- **Vista propia** en vez de una librería de gráficos: tres barras no justifican
  una dependencia en el APK.
- **Salidas = ventas**; las entradas quedan como referencia de reposición.
- **Sin ventas** se ordena por stock: es la plata quieta en la bodega, que es la
  pregunta real detrás de «qué no se vende».
- Filtro de categoría presente en las tres tarjetas y en los KPIs: un solo
  spinner, todo el panel acotado.

## Verificación

- `./gradlew :app:assembleDebug` → BUILD SUCCESSFUL.
- `./gradlew :app:testDebugUnitTest` → suite completa (ver informe de la sesión).
- PanelGraficosTest corre contra SQLite de verdad (Robolectric) y siembra fechas
  propias para probar los cortes de periodo.

## Fuera de alcance (siguiente iteración si lo pide)

- Comparación entre periodos (mes actual vs. anterior).
- Exportar el panel a PDF.
- Gráfico de línea por día.
