# Proyecto Wearables para Food.com

**INF3862 — Plataformas de Big Data para Data Science**  
Pontificia Universidad Católica de Chile

## Descripción

Diseño de una plataforma que integra recetas de Food.com con datos de dispositivos wearables para analizar el consumo calórico y la actividad física de los usuarios.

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

## Tecnologías

- **PostgreSQL:** operaciones transaccionales (OLTP).
- **DuckDB:** consultas analíticas (OLAP).
- **Parquet:** almacenamiento analítico columnar.
- **Python:** procesamiento e integración de datos.

En E2 se utilizan Python, DuckDB, pandas, PyArrow, Matplotlib y JupyterLab en un entorno administrado con `uv`. PostgreSQL permanece como propuesta operacional de E1; Spark se evalúa conceptualmente como alternativa de escalamiento. No se requiere Airflow para ejecutar el notebook.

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
│       ├── anexos/
│       └── src/
├── datos/
│   ├── foodcom/
│   ├── wearable/
│   ├── silver/              # Generada por el notebook
│   ├── gold/                # Generada por el notebook
│   └── LEEME.md
├── pyproject.toml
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

## Reproducibilidad de E2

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

### Ejecución del notebook

Desde la raíz del repositorio:

```bash
uv run jupyter lab entregas/E2/src/pipeline.ipynb
```

En JupyterLab, ejecutar **Kernel → Restart Kernel and Run All Cells**. El notebook identifica la raíz del proyecto mediante `pyproject.toml` y utiliza rutas relativas.

Las fuentes originales permanecen intactas. La ejecución reconstruye las salidas en `datos/silver/` y `datos/gold/`; no almacenar archivos manuales en estas carpetas. Los tiempos experimentales pueden variar según el hardware y la caché. La recuperación ante fallos parciales es una propuesta de diseño, no una funcionalidad implementada.

## Documentación

- `entregas/E1/informe.pdf`: informe de la primera entrega.
- `entregas/E1/anexos/queries/`: consultas SQL propuestas.
- [Informe de la segunda entrega](entregas/E2/informe.pdf).
- [Notebook de la segunda entrega](entregas/E2/src/pipeline.ipynb).
- [Registro de decisiones](decisiones.md).

## Autor

Daniel Pérez Bernardi

