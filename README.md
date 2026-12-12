# Segmentación de clientes mediante RFM y K-Means
<p align="center">
  <img width="700" height="400" alt="Segmentación de Clientes" src="https://github.com/user-attachments/assets/9e80284f-2ca0-4fe4-aaf4-ddba240a06d6" />
</p>

## Contexto y objetivo

No todos los clientes tienen el mismo comportamiento ni requieren la misma estrategia comercial. Algunos compran frecuentemente y generan un alto volumen de ingresos, mientras que otros realizan compras ocasionales o llevan tiempo sin volver al negocio.

Este proyecto explora el potencial de K-Means, un algoritmo de *Machine Learning* no supervisado, para identificar perfiles de clientes a partir de su historial de compras mediante el análisis **RFM (Recency, Frequency, Monetary)**.

## Análisis RFM: simplicidad e interpretabilidad

Una de las principales ventajas de RFM es su capacidad de resumir el historial de compras de un cliente en tres variables fáciles de interpretar:

| Variable            | ¿Qué mide?                                                   | ¿Qué permite entender?                                    |
| ------------------- | -------------------------------------------------------------- | ----------------------------------------------------------- |
| Recencia (R)        | Días desde la última compra                                  | Qué tan reciente es su relación comercial con el negocio. |
| Frecuencia (F)      | Número de facturas de compra distintas                        | Qué tan recurrente es el cliente.                          |
| Valor monetario (M) | Importe acumulado de las compras, descontando las devoluciones | Cuánto ha aportado el cliente en ventas netas.             |

## Datos y metodología

Se utiliza el dataset [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), de Daqing Chen, publicado en el UCI Machine Learning Repository. Se analiza la hoja `Year 2009-2010`, que contiene 525.461 registros transaccionales.

El proceso incluye:

1. **Limpieza de datos:** exclusión de registros sin identificador de cliente y devoluciones.
2. **Construcción de variables RFM:** agregación de las compras por cliente, obteniendo 4.312 perfiles.
3. **Análisis exploratorio:** estudio de distribuciones, asimetrías y valores atípicos.
4. **Preprocesamiento:** filtrado mediante el rango intercuartílico (IQR) y exploración de transformaciones logarítmicas y estandarización.
5. **K-Means SIN OUTLIERS:** entrenamiento del modelo no supervisado únicamente con **datos no aberrantes** estandarizados, con el objetivo de captar la clientela "usual" del negocio.

   * **Determinación del número de grupos `(K)`:** mediante el coeficiente de silueta, método del codo y evaluación autónoma.
   * **Visualización:** caracterización de cada segmento mediante las medianas de sus variables RFM y visualización interactiva con Plotly.
   * **Sugerencia de estrategias focalizadas:** estrategias de fidelización, reactivación, seguimiento, etc.
6. **K-Means CON OUTLIERS:** entrenamiento del modelo no supervisado únicamente con **datos atípicos** estandarizados, porque pueden ser de gran interés para el negocio, cuando se trata de `Valor Monetario` muy alto, por ejemplo.

   * **Determinación del número de grupos `(K)`:** mediante el coeficiente de silueta, método del codo y evaluación autónoma.
   * **Visualización:** caracterización de cada segmento mediante las medianas de sus variables RFM y visualización interactiva con Plotly.
   * **Sugerencia de estrategias focalizadas:** estrategias de fidelización, reactivación, seguimiento, etc.

## Resultados

### K-Means sin outliers

| Segmento               | Clientes | Recencia mediana (días) | Frecuencia mediana | Valor monetario mediano (£) | Participación en ventas netas (%) |
| ---------------------- | -------: | -----------------------: | -----------------: | ---------------------------: | ---------------------------------: |
| Clientes de Alto Valor |      504 |                       21 |                  7 |                     2.381,66 |                            14,30 % |
| Clientes Regulares     |      890 |                       35 |                  4 |                     1.215,31 |                            13,60 % |
| Clientes Emergentes    |    1.447 |                       45 |                  2 |                       370,05 |                             7,10 % |
| Clientes Inactivos     |      819 |                      219 |                  1 |                       291,76 |                             3,96 % |

![Segmentación RFM sin outliers](image/README/1797047701968.png)

La visualización de estos perfiles está disponible en [`segmentacion_rfm_interactiva.html`](output/segmentacion_rfm_interactiva.html). Para interactuar con el gráfico, descarga el archivo y ábrelo en un navegador.

### K-Means con outliers

| Segmento           | Clientes | Recencia mediana (días) | Frecuencia mediana | Valor monetario mediano (£) | Participación en ventas netas (%) |
| ------------------ | -------: | -----------------------: | -----------------: | ---------------------------: | ---------------------------------: |
| Clientes Top       |      453 |                       11 |                 13 |                     5.281,13 |                            44,22 % |
| Clientes Premium   |       10 |                      2,5 |              105,5 |                   105.167,58 |                            15,43 % |
| Clientes Inactivos |      189 |                      358 |                  1 |                       215,46 |                             1,40 % |

![Segmentación RFM con outliers](image/README/1797047722898.png)

La visualización de estos perfiles está disponible en [`segmentacion_rfm_outliers_interactiva.html`](output/segmentacion_rfm_outliers_interactiva.html). Para interactuar con el gráfico, descarga el archivo y ábrelo en un navegador.

**Nota:** La participación en ventas netas se calcula respecto al valor monetario total de los 4.312 clientes analizados, considerando ambos modelos.

## Aplicaciones para el negocio

La segmentación permite diseñar estrategias comerciales diferenciadas según el comportamiento, valor y potencial de crecimiento de los clientes. Se propone una jerarquía de prioridad estratégica que facilite la asignación de recursos y la toma de decisiones comerciales.

| Prioridad | Segmento                          | Objetivo estratégico              | Posibles acciones comerciales                                                                                                                        |
| --------- | --------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alta      | Clientes Premium                  | Retención                         | Ofrecer atención personalizada y beneficios exclusivos. Investigar si corresponden a clientes mayoristas para adaptar la oferta a sus necesidades. |
| Alta      | Clientes Top                      | Retención y fidelización         | Implementar programas de fidelización, beneficios diferenciados y seguimiento continuo de su actividad comercial.                                   |
| Alta      | Clientes de Alto Valor            | Fidelización y crecimiento        | Mantener su recurrencia mediante beneficios exclusivos, recomendaciones personalizadas e incentivos de compra.                                       |
| Media     | Clientes Regulares                | Incremento del valor comercial     | Incentivar una mayor frecuencia y volumen de compra mediante recomendaciones personalizadas. Monitorear posibles señales de abandono.              |
| Media     | Clientes Emergentes               | Desarrollo del potencial comercial | Incentivar nuevas compras, mejorar la experiencia del cliente y fomentar su transición hacia segmentos de mayor valor.                              |
| Baja      | Clientes Inactivos (sin outliers) | Reactivación                      | Campañas de recuperación de bajo coste, identificar los posibles motivos de inactividad y evaluar la respuesta de los clientes a dichas campañas. |
| Baja      | Clientes Inactivos (outliers)     | Recuperación selectiva            | Campañas de recuperación de bajo coste, identificar los posibles motivos de inactividad y evaluar la respuesta de los clientes a dichas campañas. |

**Nota:** Estas acciones comerciales son sugerencias que deben concretarse de acuerdo con los objetivos del negocio. No siempre resulta conveniente aplicar estrategias a todo tipo de clientes, eso sería un desperdicio de recursos y tiempo.

### Evaluación de las estrategias

Para medir la efectividad de las acciones comerciales, se puede realizar un seguimiento periódico de estas métricas:

- **Tasa de retención:** mantenimiento de los clientes de mayor valor.
- **Tasa de reactivación:** recuperación de clientes inactivos.
- **Frecuencia de compra:** evolución de la recurrencia de los clientes.
- **Valor monetario:** evolución del gasto por cliente y segmento.
- **Migración entre segmentos:** transición de clientes hacia perfiles de mayor o menor valor.

## Alcance y consideraciones

- K-Means identifica similitudes en el comportamiento histórico; no predice por sí solo la probabilidad de abandono ni la rentabilidad futura.
- Los segmentos representan el comportamiento de los clientes durante el periodo analizado y pueden cambiar con el tiempo.
- La prioridad estratégica asignada a cada segmento constituye una propuesta comercial basada en sus características RFM.
- La efectividad de las estrategias comerciales propuestas debe validarse mediante su implementación y el seguimiento de indicadores de rendimiento.

## Tecnologías y ejecución

Python, Jupyter Notebook, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn y Plotly.

Instala las dependencias:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly openpyxl notebook
```

Desde la carpeta del proyecto, ejecuta `jupyter notebook` y abre [`mainNotebook.ipynb`](mainNotebook.ipynb). El dataset debe estar en `input/online_retail_II.xlsx`.
