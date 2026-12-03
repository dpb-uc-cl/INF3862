# Datos del proyecto · INF3862 Plataformas Big Data para Data Science

```
foodcom/
  recipes.parquet    522.517 recetas (Food.com)
  reviews.parquet    1.401.982 reseñas de 271.907 usuarios (Food.com)
wearable/
  dispositivos.csv   relojes vinculados a usuarios de Food.com
  mediciones/        mediciones de los relojes, por día y hora de recepción
  sesiones.jsonl     actividades registradas
  comidas.csv        recetas preparadas por los usuarios
  LEEME.md           diccionario de datos del wearable
```

## Cómo se relacionan

- `wearable/dispositivos.csv` → `AuthorId` es el usuario de `foodcom/reviews.parquet`.
- `wearable/comidas.csv` → `AuthorId` (usuario) y `RecipeId` (receta de `foodcom/recipes.parquet`).
- En `foodcom/recipes.parquet`, `AuthorId` es el **autor de la receta**, no quien la cocina o la reseña.

## Fuentes

- Food.com - Recipes and Reviews, Kaggle, licencia CC0:
  https://www.kaggle.com/datasets/irkaal/foodcom-recipes-and-reviews
  Varias columnas de `recipes.parquet` son listas (ingredientes, palabras clave,
  instrucciones, imágenes) y los tiempos vienen en duración ISO 8601 (p. ej. `PT45M`).
- Wearable: datos sintéticos creados por el equipo docente para este curso.

## Preparación de los datos para E2

Obtener los archivos originales desde Canvas y conservar la estructura indicada
anteriormente dentro del directorio `datos/`, en la raíz del repositorio.
Mantener los archivos `.jsonl.gz` de `wearable/mediciones/` en sus subdirectorios
originales, sin descomprimirlos ni modificar su organización.

No es necesario preparar una muestra manual: el notebook selecciona de forma
determinista 50 usuarios wearable y sus 53 dispositivos, conservando el período
histórico disponible.

## Ejecución y datos generados

Desde la raíz del repositorio, con `uv` instalado:

```bash
uv sync --locked
uv run jupyter lab entregas/E2/src/pipeline.ipynb
```

Ejecutar todas las celdas en orden. El notebook utiliza los datos originales
como capa Bronze y genera las siguientes carpetas:

- `datos/silver/`: datos normalizados y depurados en Parquet, con particiones
  por año y mes local para comidas, sesiones y mediciones, además de los
  registros en cuarentena.
- `datos/gold/`: tablas de hechos y dimensiones para las consultas analíticas.

Las fuentes originales permanecen intactas. Las salidas Silver y Gold se
reconstruyen durante la ejecución y no requieren preparación manual.
No almacenar archivos manuales en estas carpetas ni incorporar los datasets
originales o generados al repositorio Git.
