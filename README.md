# Segmentación de clientes mediante RFM y K-Means

## Contexto y objetivo

No todos los clientes tienen el mismo comportamiento ni requieren la misma estrategia comercial. Algunos compran frecuentemente y generan un alto volumen de ingresos, mientras que otros realizan compras ocasionales o llevan tiempo sin volver al negocio.

Este proyecto explora el potencial de un modelo de *Machine Learning* como es **Kmeans** para identificar perfiles de clientes a partir de su historial de compras, con el análisis **RFM (Recency, Frequency, Monetary).**

## Análisis RFM: simplicidad e interpretabilidad

Una de las principales ventajas de RFM es su capacidad de resumir el historial de compras de un cliente en tres variables fáciles de interpretar:

| Variable            | ¿Qué mide?                                   | ¿Qué permite entender?                                    |
| ------------------- | ---------------------------------------------- | ----------------------------------------------------------- |
| Recencia (R)        | Días desde la última compra                  | Qué tan reciente es su relación comercial con el negocio. |
| Frecuencia (F)      | Número de facturas de compra distintas        | Qué tan recurrente es el cliente.                          |
| Valor monetario (M) | Importe acumulado de las compras en el periodo | Cuánto ha aportado en ventas brutas al negocio.            |

## Datos y metodología

Se utiliza el dataset [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), de Daqing Chen, publicado en el UCI Machine Learning Repository. Se analiza la hoja `Year 2009-2010`, que contiene 525.461 registros transaccionales.

El proceso incluye:

1. **Limpieza de datos:** exclusión de registros sin identificador de cliente, precios no positivos y cantidades no positivas.
2. **Construcción de variables RFM:** agregación de las compras por cliente, obteniendo 4.312 perfiles.
3. **Análisis exploratorio:** estudio de distribuciones, asimetrías y valores atípicos.
4. **Preprocesamiento:** filtrado mediante el rango intercuartílico (IQR) y exploración de transformaciones logarítmicas y estandarización. Se conservan 3.521 clientes para el clustering.
5. **Segmentación con K-Means:** evaluación del número de grupos mediante el método del codo y el coeficiente de silueta, y selección de tres clusters.
6. **Visualización:** caracterización de cada segmento mediante las medianas de sus variables RFM y visualización interactiva con Plotly.

## Resultados

Se identificaron tres segmentos en la ejecución registrada en el notebook:

| Segmento            | Clientes | Recencia mediana (días) | Frecuencia mediana | Valor monetario mediano (£) |
| ------------------- | -------: | -----------------------: | -----------------: | ---------------------------: |
| Clientes habituales |      936 |                       41 |                  3 |                     1.147,52 |
| Clientes en riesgo  |    2.118 |                       77 |                  1 |                       323,97 |
| Clientes leales     |      467 |                       30 |                  6 |                     2.215,78 |

La visualización de estos perfiles está disponible en [`segmentacion_rfm_interactiva.html`](segmentacion_rfm_interactiva.html). Para interactuar con el gráfico, descarga el archivo y ábrelo en un navegador. Cada burbuja representa un segmento: los ejes muestran las medianas de recencia y valor monetario, y su tamaño representa la frecuencia mediana.

## Aplicaciones para el negocio

La segmentación permite pasar de una estrategia comercial generalizada a una estrategia diferenciada según el comportamiento de los clientes.

| Segmento            | Posibles acciones comerciales                                                                             |
| ------------------- | --------------------------------------------------------------------------------------------------------- |
| Clientes leales     | Programas de fidelización, beneficios exclusivos y acciones para mantener su recurrencia.                |
| Clientes habituales | Recomendaciones personalizadas, venta cruzada e incentivos para aumentar la frecuencia de compra.         |
| Clientes en riesgo  | Campañas de reactivación y análisis individual para priorizar clientes con potencial de recuperación. |

### ¿Qué clientes vale la pena recuperar?

Uno de los usos más interesantes del análisis RFM es identificar clientes que llevan tiempo sin comprar, pero que históricamente han tenido una frecuencia elevada o un aporte monetario importante.

No necesariamente es conveniente destinar los mismos recursos a recuperar a un comprador ocasional que a un cliente anteriormente recurrente y de alto valor.

Claro que para validar estas oportunidades en un entorno real, sería necesario considerar los márgenes, el coste de las campañas y medir su impacto mediante experimentos controlados.

## Alcance y consideraciones

- K-Means identifica similitudes en el comportamiento histórico; no predice por sí solo la probabilidad de abandono ni la rentabilidad futura.
- Los 791 clientes excluidos mediante IQR merecen un análisis separado, ya que algunos podrían representar clientes excepcionalmente valiosos.
- El valor monetario representa compras brutas observadas, no beneficio ni valor del cliente a lo largo de su vida (CLV).
- En la implementación actual, K-Means se ajusta sobre las variables originales después del filtrado IQR. Como mejora, se propone aplicar las variables transformadas y estandarizadas de forma consistente en la selección de K y el entrenamiento, y volver a evaluar los segmentos.

## Tecnologías y ejecución

Python, Jupyter Notebook, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn y Plotly.

Instala las dependencias:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly openpyxl notebook
```

Desde la carpeta del proyecto, ejecuta `jupyter notebook` y abre [`mainNotebook.ipynb`](mainNotebook.ipynb). El dataset debe estar en `input/online_retail_II.xlsx`.

## Conclusión

El principal valor de este proyecto radica en la combinación de la capacidad de K-Means para identificar patrones en los datos con la facilidad de interpretación que ofrece RFM. Juntos permiten convertir un historial de transacciones en perfiles comprensibles y accionables, que sirven como punto de partida para mejorar la fidelización, priorizar la recuperación de clientes y asignar los recursos comerciales con mayor criterio.
