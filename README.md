## Fase 1: Exploración inicial de los datos

Base de datos construida con SQLite a partir de los 9 archivos CSV de Olist
(Brazilian E-Commerce Public Dataset).

### Hallazgos

**1. Estado de los pedidos**
Del total de 99,441 pedidos, 96,478 (~97%) fueron entregados (`delivered`).
El resto se reparte entre `shipped`, `canceled`, `unavailable`, `invoiced`,
`processing`, `created` y `approved`.

**2. Periodo que cubre el dataset**
Del 4 de septiembre de 2016 al 17 de octubre de 2018 (aproximadamente 2 años).

**3. Clientes únicos vs. identificadores**
Hay 99,441 `customer_id` y 96,096 clientes únicos (`customer_unique_id`).
Solo ~3.4% de los pedidos corresponden a compras repetidas, lo que sugiere
que la mayoría de los clientes compra una sola vez. Este será un punto clave
en el análisis de retención y en la segmentación RFM.

> Nota técnica: `customer_id` cambia en cada pedido, por lo que para
> identificar personas reales se usa siempre `customer_unique_id`.

## Fase 2: Preguntas de negocio (SQL)

**Ventas mensuales (pedidos entregados)**
- Crecimiento rápido durante 2017: de R$ 112 mil (ene) a R$ 648 mil (oct) al mes.
- Pico en noviembre de 2017 (R$ 988 mil, posiblemente Black Friday).
- En 2018 las ventas se aplanan entre R$ 826 mil y R$ 978 mil mensuales.
- El crecimiento vino del volumen de pedidos; el ticket promedio se mantuvo en ~R$ 130-140.
- 2016 y sep-oct 2018 tienen datos incompletos y se excluyen del análisis de tendencia.

**Categorías**
- Las 10 principales concentran ~62% de los ingresos.
- Líderes: health_beauty, watches_gifts y bed_bath_table.
- bed_bath_table vende más unidades pero genera menos ingresos que
  watches_gifts por su menor precio promedio.

## Fase 3: Limpieza y EDA (Python)

**Limpieza**
- Fechas convertidas de texto a datetime; 0 filas duplicadas en 112,650.
- 2,454 artículos sin fecha de entrega: pedidos enviados, cancelados
  o en proceso (solo 8 son inconsistencias marcadas como "delivered").
- 1,603 artículos sin categoría (1.4%): se etiquetaron "sin_categoria".

**Hallazgos**
- Mediana de entrega: 10.2 días; p90: 22.9 días. Solo 0.3% supera
  los 60 días (no se eliminaron, se reportan con mediana y percentiles).
- 7.8% de los artículos llegó después de la fecha estimada.
- Los tiempos de entrega varían mucho por estado: SP ~7 días vs. AM ~26.
- Validación cruzada: los ingresos mensuales en Python coinciden con SQL.

## Fase 4: Segmentación RFM (Python)

**Metodología**
- Unidad de análisis: cliente real (customer_unique_id); 93,358 clientes
  con al menos un pedido entregado.
- Recencia medida contra el final del dataset (oct-2018); monetario =
  gasto total en productos (sin flete).
- R y M en cuartiles (1-4). F en dos niveles (1 compra vs. recompra),
  porque el 97% de los clientes compró una sola vez.
- "Perdidos" es una etiqueta de convención: no implica que el cliente
  no volvería a comprar.

**Hallazgos**
- Solo 3.0% de los clientes (2,801) volvió a comprar.
- "Nuevos de alto valor": 24.0% de los clientes y 39.2% de los ingresos
  (R$ 5.2 M). Es la mayor oportunidad para impulsar una segunda compra.
- Perdidos y Únicos en riesgo: 48.4% de los clientes y 47.2% de los
  ingresos históricos, con una sola compra hace más de ~220 días.
- Campeones y Leales en riesgo: 3.0% de los clientes, gasto medio de
  R$ 255-264.

**Recomendaciones**
- Nuevos de alto valor: campaña de segunda compra poco después de la
  primera (probar con un test A/B).
- Únicos en riesgo: reactivación antes de que pasen a "Perdidos".
- Leales en riesgo: contacto personalizado (solo 1,252 clientes).
- Campeones: programa de lealtad.
- Perdidos: acciones de bajo costo, sin inversión fuerte.
- Escenario ilustrativo: si 5% de los Nuevos de alto valor recomprara,
  serían ~R$ 259 mil adicionales (~2% de los ingresos históricos).