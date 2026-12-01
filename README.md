# RappiPlus: ¿cuánto queda realmente de cada venta?

**Proyecto individual · Power BI**

![Overview ejecutivo](Overview.png)

## Contexto y problema

RappiPlus es una plataforma de comercio electrónico (caso de estudio con datos de práctica) que vende electrónica, hogar y moda en varios países de Latinoamérica. La gerencia necesitaba un tablero ejecutivo para seguir ingresos y rentabilidad en el primer semestre de 2025, y saber qué productos generan valor real después de costos y marketing.

## Lo que hice

- **Limpié y preparé los datos** de pedidos (tabla `orders_clean`), incluyendo el manejo de registros sin país, que agrupé como "Desconocido".
- Creé **medidas DAX** de revenue, costo, profit por orden, margen bruto, gasto en marketing, ticket promedio, productos por orden y **revenue acumulado del año (YTD)**.
- Construí un dashboard de tres páginas:
  - **Overview ejecutivo:** indicadores principales, evolución mensual de ingresos y utilidad, YTD y margen por producto.
  - **Detalle:** filtros por mes, categoría y país, con la tabla de pedidos y formato condicional en la utilidad.
  - **Detalle por producto:** página de profundización (drill-through) con botón de regreso.

## Hallazgos (enero a junio de 2025)

De cada $100 que vende RappiPlus, solo le quedan $30:

| Concepto | Valor | % de ingresos |
|---|---:|---:|
| Ingresos | $9,61 M | 100 % |
| − Costo de productos | $3,83 M | 40 % |
| **= Utilidad bruta** | **$5,78 M** | **60 %** |
| − Gasto en marketing | $2,87 M | 30 % |
| **= Utilidad final** | **$2,91 M** | **30 %** |

- **$9,61 millones en ingresos** en unos 25.000 pedidos, con un ticket promedio de $386 y 1,5 productos por pedido. Las ventas fueron **estables** (entre $1,44 y $1,66 millones al mes).
- **El margen bruto es sano (60 %), pero el marketing absorbe casi la mitad** de la utilidad bruta.
- **No todos los productos más vendidos son rentables.** La aspiradora (Vacuum) y los tenis (Sneakers) combinan alto volumen y buen margen. La licuadora y la chaqueta venden igual, pero dejan poco. La **Laptop Gaming se vende con margen negativo**.

![Detalle](Detalle.png)

![Detalle por producto](Detalle_producto.png)

## Recomendación

- Revisar el precio o el costo de la Laptop Gaming, o dejar de promocionarla.
- Medir el retorno del gasto en marketing por producto o canal, porque es la palanca que más afecta la utilidad.
- Priorizar en las campañas los productos de alto margen.

## Herramientas y habilidades

Power BI · Power Query (limpieza de datos) · DAX (YTD, márgenes, KPIs) · navegación entre páginas (drill-through) · formato condicional

## Archivos

- `1_Proyecto_final.pbix`: archivo de Power BI (se abre con Power BI Desktop, gratuito).
- Archivos `.png`: capturas del dashboard.
