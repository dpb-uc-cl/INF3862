# Proyecto Wearables para Food.com

**INF3862 — Plataformas de Big Data para Data Science**  
Pontificia Universidad Católica de Chile

## Descripción

Diseño de una plataforma que integra recetas de Food.com con datos de dispositivos wearables para analizar el consumo calórico y la actividad física de los usuarios. El producto está dirigido a usuarios de Food.com que utilizan estos dispositivos y busca apoyar la planificación nutricional mediante la predicción de las calorías registradas por el wearable durante el día siguiente. La predicción es informativa y no representa necesariamente el gasto energético total ni constituye una recomendación clínica.

## Entrega 1

Esta entrega es **conceptual**. Se presenta el diseño inicial de la plataforma, sin implementar ni desplegar los sistemas propuestos.

Incluye:

- Caracterización de las fuentes de datos.
- Modelo relacional OLTP.
- Modelo dimensional OLAP.
- Seis consultas SQL en pseudocódigo.
- Arquitectura inicial.

## Entrega 2

Implementación local del pipeline de ingesta y procesamiento sobre una muestra determinista de 50 usuarios wearable y 53 dispositivos, conservando el período histórico disponible.

Incluye:

- Arquitectura ELT con capas Bronze, Silver y Gold.
- Normalización de dispositivos, seis reglas de calidad y enriquecimiento temporal.
- Persistencia en Parquet ZSTD, con particiones por año y mes local para los datos temporales.
- Dos tablas de hechos y tres dimensiones, con validaciones de integridad y conservación de agregados.
- Ejecución de las consultas analíticas Q4, Q5 y Q6.
- Benchmark CSV frente a Parquet y análisis de escalabilidad a uno y tres años.
- Diseño del DAG, tratamiento de registros tardíos y propuesta de recuperación ante fallos.

En la ejecución documentada, Parquet obtuvo una aceleración de 9,58 veces y una reducción del almacenamiento del 95,91 % respecto de CSV. Los resultados corresponden al entorno experimental local.

## Entrega 3

Evolución del pipeline de E2, incorporación de Machine Learning y diseño de la arquitectura final de la plataforma.

Se decidió separar el notebook original en `pipeline.ipynb` y `modelamiento.ipynb`, debido a que el tamaño y la cantidad de resultados del pipeline ralentizaban el trabajo con el notebook completo. Las correcciones del feedback se incorporaron en el pipeline, mientras que el notebook de modelamiento carga directamente los archivos finales generados por este.

Incluye:

- Correcciones derivadas del feedback de E1 y E2, incluyendo R07 para detectar comidas duplicadas por contenido y proximidad temporal.
- Evaluación de los retrasos de recepción y definición de una ventana de reprocesamiento de cinco días.
- Dataset predictivo versionado con 2.440 observaciones usuario-día y 15 variables predictoras, metadatos JSON y SHA-256.
- Construcción de variables históricas de tres y siete días considerando el momento de recepción de las mediciones.
- Separación temporal de entrenamiento, validación y prueba, considerando la maduración de las etiquetas.
- Comparación del promedio histórico de siete días con Random Forest Regressor y evaluación de 120 configuraciones de hiperparámetros.
- Registro de parámetros, métricas, modelos y artefactos mediante MLflow Tracking.
- Diseño de arquitectura productiva, alternativas tecnológicas, estimación preliminar de costos, operación y gobernanza.

### Resultados del modelamiento

Resultados sobre el conjunto de prueba temporal de 420 observaciones, correspondiente al período del 5 al 13 de febrero de 2008:

| Modelo | MAE (kcal) | RMSE (kcal) | R² |
|---|---:|---:|---:|
| Promedio histórico de siete días | 137,7580 | 194,8773 | 0,7484 |
| Random Forest definitivo | 131,2728 | 183,1946 | 0,7777 |

Random Forest reduce el MAE en un 4,71 % y el RMSE en un 5,99 % respecto del baseline. La mejora es moderada y corresponde a un período de prueba breve, con datos wearable sintéticos y usuarios conocidos. No constituye una validación productiva.

## Tecnologías

- **PostgreSQL:** operaciones transaccionales (OLTP).
- **DuckDB:** consultas analíticas (OLAP).
- **Parquet:** almacenamiento analítico columnar.
- **Python:** procesamiento e integración de datos.
- **Scikit-learn:** entrenamiento y evaluación de modelos.
- **MLflow:** seguimiento experimental y almacenamiento de modelos y artefactos.

En E2 se utilizan Python, DuckDB, pandas, PyArrow, Matplotlib y JupyterLab en un entorno administrado con `uv`. PostgreSQL permanece como propuesta operacional de E1; Spark se evalúa conceptualmente como alternativa de escalamiento. En E3 se incorporan NumPy, Scikit-learn y MLflow. AWS, Airflow, Spark, Iceberg y MLflow Model Registry forman parte de la arquitectura productiva propuesta; no se requiere desplegarlos para ejecutar los notebooks.

## Estructura del repositorio

```text
.
├── README.md
├── decisiones.md
├── entregas/
│   ├── E1/
│   │   ├── informe.pdf
│   │   └── anexos/
│   │       ├── parquets.txt
│   │       ├── queries/
│   │       │   ├── q1.sql
│   │       │   ├── q2.sql
│   │       │   ├── q3.sql
│   │       │   ├── q4.sql
│   │       │   ├── q5.sql
│   │       │   └── q6.sql
│   │       ├── resumen_volumen.csv
│   │       └── resumen_volumen.json
│   ├── E2/
│   │   ├── informe.pdf
│   │   ├── anexos/
│   │   └── src/
│   │       └── pipeline.ipynb
│   └── E3/
│       ├── informe.pdf
│       ├── anexos/
│       │   └── images/       # Capturas de MLflow y diagrama arquitectura
│       └── src/
│           ├── pipeline.ipynb
│           └── modelamiento.ipynb
├── datos/
│   ├── foodcom/
│   ├── wearable/
│   ├── silver/              # Generada por el notebook
│   ├── gold/                # Generada por el notebook
│   ├── E3/                  # Salidas independientes de E3
│   │   ├── silver/
│   │   ├── gold/
│   │   ├── benchmark/
│   │   └── mlflow/
│   └── LEEME.md
├── pyproject.toml
├── src/
│   └── inf3862/
│       └── __init__.py
└── uv.lock
```

Se omiten archivos auxiliares de Git y pruebas para simplificar la estructura.

## Datos

Los datos originales se obtienen desde Canvas y se ubican en `datos/foodcom/` y `datos/wearable/`, siguiendo las rutas que utiliza el notebook. No es necesario subir los datasets al repositorio. El diccionario y las fuentes se describen en [datos/LEEME.md](datos/LEEME.md).

```text
datos/
├── foodcom/
│   ├── recipes.parquet
│   └── reviews.parquet
└── wearable/
    ├── dispositivos.csv
    ├── comidas.csv
    ├── sesiones.jsonl
    └── mediciones/          # Archivos .jsonl.gz en sus subdirectorios originales
```

La muestra se selecciona automáticamente en el notebook mediante el ordenamiento de identificadores de usuario y la extracción de los registros relacionados. No es necesario preparar una muestra manual.

El conjunto analizado contiene aproximadamente **17,49 millones de registros**. Los resultados del análisis de volumen se encuentran en `entregas/E1/anexos/`.

## Reproducibilidad

El proyecto utiliza `uv` para administrar Python y las dependencias. Las versiones del entorno utilizado en E2 son:

| Componente | Versión |
|---|---|
| Sistema operativo | Linux x86_64 (WSL2) |
| uv | 0.13.8 |
| Python | 3.13.18 |
| DuckDB | 2.0.1 |
| pandas | 3.1.2 |
| PyArrow | 26.0.1 |
| Matplotlib | 3.11.2 |
| JupyterLab | 4.6.6 |
| IPykernel | 7.4.0 |

En E3 se incorporaron NumPy 2.5.5, Scikit-learn 1.10.0,
MLflow 3.18.1 y skops 0.16.0. El entorno final fue
validado con Python 3.13.18 y uv 0.13.10.

Las versiones de las dependencias directas se encuentran
fijadas en `pyproject.toml`, mientras que `uv.lock`
conserva la resolución completa de las dependencias.
El proyecto restringe su ejecución a Python 3.13.x.

### Instalación del entorno

Requisitos: disponer de `uv` y de los datos originales en las rutas indicadas. Las dependencias se declaran en `pyproject.toml` y sus versiones resueltas se registran en `uv.lock`.

Desde la raíz del repositorio:

```bash
uv sync --locked
```

### Verificación del entorno

```bash
uv --version
uv run python --version
uv lock --check
uv pip check
uv tree --depth 1
```

Durante la validación de E2 se resolvieron 105 paquetes y se comprobó la compatibilidad de los 102 paquetes instalados, sin detectar conflictos.

### Ejecución de E2

Desde la raíz del repositorio:

```bash
uv run jupyter lab entregas/E2/src/pipeline.ipynb
```

En JupyterLab, ejecutar **Kernel → Restart Kernel and Run All Cells**. El notebook identifica la raíz del proyecto mediante `pyproject.toml` y utiliza rutas relativas.

Las fuentes originales permanecen intactas. La ejecución reconstruye las salidas en `datos/silver/` y `datos/gold/`; no almacenar archivos manuales en estas carpetas. Los tiempos experimentales pueden variar según el hardware y la caché. La recuperación ante fallos parciales es una propuesta de diseño, no una funcionalidad implementada.

### Ejecución de E3

Desde la raíz del repositorio, después de instalar las dependencias y preparar los datos:

```bash
uv run jupyter lab entregas/E3/src/pipeline.ipynb
```

Ejecutar **Kernel → Restart Kernel and Run All Cells**. El pipeline aplica las correcciones de E3 y genera sus propias salidas en `datos/E3/silver/`, `datos/E3/gold/` y `datos/E3/benchmark/`, sin sobrescribir las salidas de E2 ni modificar las fuentes originales.

Una vez finalizado el pipeline, abrir y ejecutar el notebook de modelamiento:

```bash
uv run jupyter lab entregas/E3/src/modelamiento.ipynb
```

El notebook carga las salidas de E3, construye el dataset predictivo, realiza la separación temporal, entrena y evalúa los modelos y registra los experimentos en MLflow. El dataset versionado `prediccion_calorias_diarias` se conserva en Gold junto con sus metadatos.

No es necesario ejecutar E2 antes de E3. Los notebooks de E3 deben ejecutarse en el orden indicado.

### Visualización de experimentos en MLflow

Después de ejecutar el notebook de modelamiento, iniciar la interfaz de MLflow utilizando el mismo backend de tracking configurado en el notebook. Desde la raíz del repositorio:

```bash
uv run mlflow ui \
    --backend-store-uri "sqlite:///datos/E3/mlflow/tracking.db" \
    --host 127.0.0.1 \
    --port 5000
```

Abrir [http://localhost:5000](http://localhost:5000) y seleccionar el experimento `prediccion_calorias_diarias`. Si el notebook configura una URI de tracking explícita, utilizar esa misma URI mediante `--backend-store-uri` al iniciar la interfaz.

Las capturas de la ejecución experimental se encuentran en [entregas/E3/anexos/images/](entregas/E3/anexos/images/). Los registros locales de MLflow y los datos generados no forman parte del repositorio público; se regeneran mediante los notebooks.

### Alcance de la implementación

La implementación es un prototipo local reproducible. El pipeline reconstruye las capas procesadas; la actualización incremental automatizada, el despliegue cloud, la inferencia productiva, el monitoreo continuo y la promoción automática de modelos corresponden a propuestas de diseño. Los costos y objetivos operativos no han sido validados mediante un despliegue productivo.

## Documentación

- [Informe de la primera entrega](entregas/E1/informe.pdf).
- `entregas/E1/anexos/queries/`: consultas SQL propuestas.
- [Informe de la segunda entrega](entregas/E2/informe.pdf).
- [Notebook de la segunda entrega](entregas/E2/src/pipeline.ipynb).
- [Informe de la tercera entrega](entregas/E3/informe.pdf).
- [Pipeline de la tercera entrega](entregas/E3/src/pipeline.ipynb).
- [Modelamiento de la tercera entrega](entregas/E3/src/modelamiento.ipynb).
- [Arquitectura final (PDF)](entregas/E3/anexos/images/arquitectura_e3.pdf).
- [Capturas de MLflow](entregas/E3/anexos/images/).
- [Registro de decisiones](decisiones.md).

## Autor

Daniel Pérez Bernardi

