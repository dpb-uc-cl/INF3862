# Registro de decisiones — INF3862

Proyecto Wearables para Food.com.

Registro acumulativo de las decisiones arquitectónicas, metodológicas y de implementación, conforme a la sección 7 del enunciado. Las fechas corresponden a la documentación retrospectiva del registro (03-12-2026), no necesariamente al día en que se tomó cada decisión. Las alternativas se presentan como contrastes técnicos retrospectivos; no implican que todas hayan sido implementadas o evaluadas experimentalmente.

## Entrega 1 — Diseño de datos y arquitectura

| Fecha | Decisión | Alternativas consideradas | Motivo | Entrega en que cambió |
|---|---|---|---|---|
| 03-12-2026 | Integrar alimentación y actividad física como caso de uso. | Analizar únicamente recetas o actividad física. | Relacionar el consumo nutricional estimado con la actividad registrada por usuario. | E1: inicial |
| 03-12-2026 | Separar almacenamiento operacional PostgreSQL y almacenamiento analítico Parquet con DuckDB. | Una única base relacional para ambas cargas. | Diferenciar transacciones puntuales de consultas agregadas y evitar que compitan por recursos. | E1: inicial; E2 mantiene el diseño, sin implementar PostgreSQL. |
| 03-12-2026 | Utilizar procesamiento por lotes. | Streaming o microlotes. | Las fuentes históricas y la sincronización diferida permiten procesamiento periódico sin infraestructura de tiempo real. | E1: inicial; E2 precisa frecuencia diaria propuesta. |
| 03-12-2026 | Definir FactConsumo por comida y FactBalanceDiario por usuario y fecha local, con dimensiones de usuario, fecha y receta. | Una tabla plana o un único hecho. | Conservar granularidades distintas y facilitar consultas analíticas sin duplicar agregados. | E1: inicial; E2 implementa y amplía indicadores. |
| 03-12-2026 | Particionar datos analíticos temporales por año y mes local. | Sin particiones o particiones diarias. | Favorecer consultas por período sin multiplicar innecesariamente archivos pequeños. | E1: inicial; E2 implementa. |

## Entrega 2 — Ingesta y procesamiento

| Fecha | Decisión | Alternativas consideradas | Motivo | Entrega en que cambió |
|---|---|---|---|---|
| 03-12-2026 | Adoptar ELT con Bronze original, Silver normalizada y Gold dimensional. | ETL previo al almacenamiento. | Preservar fuentes, facilitar auditoría y repetir transformaciones con DuckDB. | E2: formaliza el flujo de E1. |
| 03-12-2026 | Ejecutar localmente con Python y DuckDB, gestionando dependencias mediante uv y uv.lock. | Spark local o distribuido; dependencias sin archivo de bloqueo. | Reducir complejidad operativa y reproducir el entorno experimental. | E2: implementación. |
| 03-12-2026 | Seleccionar determinísticamente 50 usuarios y sus 53 dispositivos, conservando el período completo. | Procesar toda la población o seleccionar semanas. | Limitar volumen manteniendo relaciones y cobertura temporal; no se presume representatividad estadística. | E2: nueva. |
| 03-12-2026 | Homologar esquemas Pulso S y FitBand 2 y conservar timestamps de medición y recepción. | Mantener esquemas separados o descartar recepción. | Unificar análisis y distinguir el evento de su sincronización tardía. | E2: nueva. |
| 03-12-2026 | Eliminar sesiones idénticas y deduplicar mediciones por dispositivo y timestamp, conservando primera recepción. | Conservar todos los registros o elegir última recepción. | Evitar doble conteo; las claves repetidas no presentan discrepancias en las métricas evaluadas. Se excluyeron 10 sesiones y 64.131 mediciones excedentes. | E2: nueva. |
| 03-12-2026 | Normalizar RecipeId a BIGINT, asignar categoría faltante a Sin categoría y separar referencias inválidas en cuarentena. | Eliminar silenciosamente registros o mantener referencias inválidas. | Preservar integridad y trazabilidad; ocho comidas quedaron en cuarentena en la muestra. | E2: nueva. |
| 03-12-2026 | Conservar frecuencia cardíaca faltante sin imputación. | Imputar o eliminar mediciones incompletas. | No introducir valores artificiales ni perder pasos y calorías disponibles. | E2: nueva. |
| 03-12-2026 | Derivar fecha local desde UTC y zona horaria del dispositivo. | Agregar por día UTC o fecha de recepción. | Representar el día del usuario y asignar correctamente registros tardíos. | E2: concreta el diseño temporal de E1. |
| 03-12-2026 | Persistir Silver y Gold en Parquet ZSTD; particionar datos temporales por año y mes local y mantener referencias y dimensiones sin particionar. | CSV o particionar todas las tablas. | Reducir almacenamiento y favorecer lectura analítica. El benchmark local obtuvo 9,58 veces de aceleración y 95,91 % de reducción de tamaño frente a CSV. | E2: valida y precisa E1. |
| 03-12-2026 | Estimar nutrientes multiplicando valores de receta por porciones consumidas y señalar incertidumbre si faltan porciones de receta o se superan 5.000 kcal. | Dividir por rendimiento declarado, corregir o eliminar extremos. | No aplicar correcciones sin evidencia suficiente; conservar registros y explicitar la limitación. El umbral es exploratorio, no clínico; 1.438 comidas fueron señaladas. | E2: amplía FactConsumo. |
| 03-12-2026 | Agregar comidas, sesiones y mediciones por separado antes de unirlas en FactBalanceDiario; contabilizar calorías registradas solo desde mediciones. | Unir eventos detallados antes de agregar o sumar calorías de sesiones y mediciones. | Evitar multiplicación de filas y doble conteo. | E2: precisa implementación de E1. |
| 03-12-2026 | Distinguir ausencia de registros de valores observados iguales a cero e incorporar indicadores de cobertura e incertidumbre. | Reemplazar todos los faltantes por cero. | Evitar interpretar falta de información como ausencia real de consumo o actividad. | E2: amplía hechos y consultas de E1. |
| 03-12-2026 | Ejecutar Q4, Q5 y Q6 sobre Gold persistida. | Consultar directamente fuentes detalladas. | Aprovechar agregados y dimensiones, manteniendo trazabilidad hacia Silver. | E2: implementa consultas de E1. |
| 03-12-2026 | Comparar CSV y Parquet sin particionar mediante una variante de Q6 sobre Silver, para todos los usuarios de la muestra en enero de 2008. | Medir Q6 original sobre Gold o comparar archivos con particiones diferentes. | Evaluar mayor volumen y aislar el efecto del formato respecto de agregaciones precalculadas. Diez repeticiones por formato, calentamiento y orden alternado. No mide partition pruning ni bytes leídos. | E2: adaptación experimental de Q6. |
| 03-12-2026 | Reconstruir salidas en cada ejecución completa del notebook; proponer DAG diario y reemplazo de particiones afectadas en producción. | Anexar registros en cada ejecución o desplegar Airflow inmediatamente. | Evitar acumulación de duplicados y mantener simplicidad local. La recuperación ante fallos parciales y el procesamiento incremental quedan como propuestas. | E2: precisa operación de E1. |
| 03-12-2026 | Mantener DuckDB local para el volumen actual; evaluar escalamiento vertical e incremental para todos los usuarios Food.com y Spark distribuido para crecimiento de 100 veces. | Migrar inmediatamente a Spark o mantener una sola máquina en todos los escenarios. | Las proyecciones identifican almacenamiento y procesamiento como restricciones crecientes. La migración requiere mediciones adicionales; las extrapolaciones no representan el tiempo del pipeline completo. | E2: revisa arquitectura de E1 según escala. |

## Entrega 3 — Machine learning y plataforma

Pendiente. Las decisiones futuras se incorporarán al registro indicando los cambios respecto de E1 y E2 y su justificación.
