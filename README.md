# Análisis comercial inmobiliario y cohortes de clientes · Andes Capital Real Estate

**Herramientas:** Power BI (modelo estrella, DAX, inteligencia de tiempo, columnas calculadas) · Análisis de cohortes
**Tipo de proyecto:** proyecto del programa de Análisis de Datos de TripleTen (datos ficticios con fines educativos)

## Problema de negocio
Una inmobiliaria con operación en varias ciudades necesitaba un **dashboard ejecutivo** para evaluar ingresos, ventas, canales, segmentos de clientes y si **los clientes vuelven a comprar**.

## Qué hice
- **Modelo estrella:** `hecho_ventas_propiedades` como tabla central, con `dim_clientes`, `dim_propiedades` y una tabla calendario `dim_fecha` creada con `CALENDAR` + `ADDCOLUMNS` (relaciones 1:*, filtro simple, todas activas).
- **Medidas DAX:** Ingreso Total, Cantidad de Ventas, Ticket Promedio, Comisión Total; participación % con `CALCULATE` + `ALL`; año anterior y crecimiento YoY.
- **Cohortes:** columnas calculadas `Primera Compra` (`CALCULATE` + `MIN` + `ALLEXCEPT`), `Mes Cohorte`, `Mes Venta` y `Tipo Compra` (primera compra vs. recompra); matriz de cohortes con escala de color.
- Reporte de **3 páginas:** Overview ejecutivo, Análisis comercial y Análisis de cohortes.

## Hallazgos principales
| Indicador | Valor |
|---|---|
| Ingreso total (2023–2024) | $6.012.502.170 |
| Propiedades vendidas | 8.500 |
| Ticket promedio | $707.353 |
| Comisión total | $200.627.166 |
| Crecimiento 2024 vs. 2023 | **+11,1 %** |

- **Casas** generan el mayor ingreso (37,3 %); los departamentos venden más unidades pero a menor precio.
- **Ciudad de México** genera más ingreso (53,9 %), aunque **Bogotá** tiene más ventas.
- El canal **Corredor** aporta el 72,9 % del ingreso.
- **63 % de las ventas son recompras**, pero los **clientes nuevos cayeron 67 %** (de 2.366 en 2023 a 773 en 2024): el crecimiento depende de la base existente.

## Recomendaciones
1. Reactivar la captación de clientes nuevos, aprovechando los picos de marzo–abril y septiembre–noviembre.
2. Priorizar casas y propiedades comerciales (mayor ingreso por venta).
3. Fortalecer el canal Corredor.
4. Acompañar a las cohortes de 2024 para que repitan compra como las de 2023.
5. Revisar la segmentación: el segmento "Primera vez" incluye clientes que ya compraron varias veces.

## Archivos
| Archivo | Contenido |
|---|---|
| `dashboard_andes_capital.pbix` | Dashboard en Power BI (abrir con Power BI Desktop) |
| `notebook_andes_capital.ipynb` | Enunciado, análisis de cohortes y resumen ejecutivo |
| `datos/` | Tablas fuente: `hecho_ventas_propiedades`, `dim_clientes`, `dim_propiedades` |

## Vista del dashboard
**Overview ejecutivo:** KPIs, tendencia mensual, ingresos por ciudad y comparativo YoY por mes, con filtro de año.

![Overview ejecutivo](imagenes/overview.png)

**Análisis comercial:** ingreso por tipo de propiedad, canal y segmento, y tabla con formato condicional tipo semáforo.

![Análisis comercial](imagenes/comercial.png)

**Análisis de cohortes:** primera compra vs. recompra y matriz de ventas por mes de cohorte y mes de venta.

![Análisis de cohortes](imagenes/cohortes.png)
