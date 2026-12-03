# 📊 Dashboard interactivo: calidad del aire en la Comunidad de Madrid

### 🔗 [👉 HAZ CLIC AQUÍ PARA INTERACTUAR CON EL DASHBOARD EN VIVO 👈](https://app.powerbi.com/view?r=eyJrIjoiZWNlNjZlMDQtM2MxOS00YTFhLTliZmUtNmY4M2ExZDM4MjQyIiwidCI6Ijc5ZmFkMTk4LTcxMzYtNDZhMC1iNzJkLTgyODFmOTk1ZTdmOSJ9)

![Vista previa del dashboard](dashboard_interaction_teaser.gif)

## 🎯 Propósito

Transformar **datos abiertos** públicos en una herramienta de Business Intelligence para analizar la evolución de la contaminación atmosférica en la Comunidad de Madrid, identificar patrones temporales y zonas de riesgo ambiental, y relacionar las concentraciones medidas con la meteorología y con las **fuentes de emisión** del inventario oficial.

El dashboard permite:

1. Estudiar la evolución de los **sectores y actividades emisoras** (inventario de emisiones), a nivel regional.
2. Analizar la evolución, la distribución territorial y los principales contaminantes por municipio, con foco en la ciudad de Madrid por distritos. Algunos municipios o distritos no tienen datos de ciertos contaminantes porque sus estaciones no los miden.
3. Explorar visualmente la relación entre los **parámetros meteorológicos** y las concentraciones de cada contaminante a lo largo del año.

## 🔎 Hallazgos principales

**1. La meteorología condiciona las concentraciones** (correlación de Spearman entre medias diarias de la ciudad de Madrid; 1.914 días entre 2021 y abril de 2026):

| Contaminante | Relación más marcada |
|---|---|
| NO₂ y CO | Bajan con el viento y suben con la presión |
| PM2,5 y PM10 | Bajan con el viento; PM10 sube con la temperatura |
| O₃ | Sube con la radiación solar y la temperatura y baja con la humedad |
| SO₂ | Sin relación apreciable |

El patrón es coherente con la dispersión por el viento para los contaminantes primarios del tráfico y con la formación fotoquímica en el caso del ozono.

**2. Las actividades de combustión (sector Energía del inventario) dominan las emisiones**, y dentro de ellas el **transporte por carretera** es la primera fuente (inventario 2021-2023):

- Combustión: 95 % del CO, 97 % del NOₓ, 99,5 % del SO₂ y 78 % de las PM2,5.
- Transporte por carretera: 57 % del CO, 59 % del NOₓ, 33 % de las PM2,5 y 28 % de las PM10.
- Por masa, el contaminante más emitido es el COVNM (32 %), seguido del CO (30 %) y el NOₓ (25 %). El COVNM procede sobre todo del uso de disolventes, no de la combustión. Ordenar contaminantes por masa no equivale a ordenarlos por impacto en la salud.

**3. Contaminantes y gases de efecto invernadero comparten origen.** En el inventario de GEI (2021-2023), el CO₂ supone el 85 % del CO₂-equivalente bruto y la combustión el 84 %. Por actividad: transporte por carretera 45 %, combustión residencial estacionaria 14 % y comercial/institucional 9 %. En los contaminantes locales, el comercial/institucional queda por delante del residencial en CO y PM2,5.

## 🗂️ Datos

| Fuente | Contenido | Periodo |
|---|---|---|
| Portal de datos abiertos de la Comunidad de Madrid | Calidad del aire, datos horarios, 28 municipios (sin la ciudad de Madrid) | 2021-2025 |
| Ayuntamiento de Madrid (datos abiertos) | Calidad del aire, datos diarios, 24 estaciones de la ciudad | 2021 - abril 2026 |
| Ayuntamiento de Madrid (datos abiertos) | Meteorología diaria, 26 estaciones: viento (velocidad y dirección), temperatura, humedad relativa, presión, radiación solar y precipitación | 2021 - abril 2026 |
| Inventario de Emisiones a la Atmósfera de la Comunidad de Madrid | Contaminantes (nomenclatura NFR) y gases de efecto invernadero (nomenclatura CRT), datos anuales por sector y actividad | 1990-2023 |

Los datos originales están en `data/raw` y los conjuntos listos para Power BI en `data/cleaned`.

## 🛠️ Tecnologías y método

- **Python (pandas):** unpivot de las columnas horarias y diarias, conversión del formato numérico europeo (coma decimal), fusión de tablas con atributos distintos y agrupación de datos horarios a diarios (Comunidad). En los datos de la ciudad, que ya son diarios, la limpieza consiste en el unpivot y la validación.
- **Control de calidad:** solo se conservan las lecturas validadas por la administración (`V`). En los ficheros de la Comunidad, el 2,6 % de las lecturas horarias (197.650 de 7.489.800) estaban marcadas como no válidas (`N`) y se descartaron. También se eliminan los valores vacíos.
- **Power Query:** transformaciones ligeras en la ingesta y consultas combinadas.
- **Modelado (Power BI):** modelo en estrella que conecta estaciones, magnitudes, tiempo y lugar con las mediciones.
- **DAX:** medias móviles, alertas de superación de umbrales y formato condicional de color en los gráficos.

**Umbrales:** los valores de referencia de la tabla `Magnitudes.xlsx` (por ejemplo NO₂ 40 µg/m³, PM10 50 µg/m³, PM2,5 25 µg/m³) son los límites y valores objetivo de la normativa europea (Directiva 2008/50/CE). La OMS recomienda desde 2021 valores más estrictos (por ejemplo, PM2,5 anual 5 µg/m³ y NO₂ anual 10 µg/m³).

## ⚠️ Limitaciones

- Las correlaciones usan la media de todas las estaciones de la ciudad: ocultan diferencias entre zonas y no demuestran causalidad, en el dashboard interactivo se pueden seleccionar las medidas por municipio en caso de la Comunidad de Madrid y por distrito en caso de la ciudad de Madrid, para poder ver el detalle de los datos por zona.
- Los umbrales se comparan con promedios diarios como referencia visual, aunque la normativa define cada uno para periodos distintos (anual, diario o media de 8 horas). Sin embargo, en el dashboard se permite seleccionar el detalle (año, mes, día) en el eje temporal de los gráficos para cada contaminante seleccionado, de forma que los gráficos permiten visualizar cada diferencia con los umbrales en la escala correspondiente.
- Las estaciones de estos conjuntos no miden CO₂ ni CH₄. Los gases de efecto invernadero proceden solo del inventario anual (1990-2023), que no puede cruzarse día a día con la meteorología y termina antes que las series de calidad del aire.
- No todas las estaciones miden todos los contaminantes, por lo que hay huecos en algunos municipios. Se muestra la tabla de medidas por estación en la hoja del dashboard correspondiente a contaminantes por municipio, para ver el detalle de que medidas se dispone.

## 📁 Estructura

```
├── data/
│   ├── raw/        # ficheros originales sin alterar
│   └── cleaned/    # datos que alimentan el modelo de Power BI
├── scripts/        # limpieza (pandas) y verificación de hallazgos
└── dashboard_interaction_teaser.gif
```
