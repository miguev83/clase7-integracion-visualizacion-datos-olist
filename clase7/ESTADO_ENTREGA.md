# Revisión de requisitos — Clase 7

| Requisito | Estado y evidencia |
|---|---|
| Conexión MySQL a MotherDuck con Airbyte | Se documentaron seis flujos sincronizados y la comparación de conteos entre origen y destino. |
| Modelos staging y marts | Se ejecutaron ocho modelos en `clase7_olist_staging` y `clase7_olist_marts`. La consigna menciona `main_staging` y `main_marts`; queda por confirmar si admite los nombres usados. Se comprobó que `main_staging.stg_orders` y `main_staging.stg_order_items` ya existen; no se sobrescribieron. |
| Prefect y configuración local | El flujo illustrious-vulture finalizó en Completed: Airbyte completó el trabajo 50 y dbt registró PASS=25. El archivo de configuración real permanece local. [Registro del flujo](evidencias/prefect_flujo_17_tests.txt). |
| Cinco visualizaciones y dos filtros | Se ejecutaron las cinco visualizaciones de Olist. Los filtros de fecha y estado están conectados a las cinco tarjetas; se retiraron del tablero las dos tarjetas de ejemplo. |
| `packages.yml` y `dbt deps` | Se agregó `metaplane/dbt_expectations`; `dbt deps` instaló la versión 0.10.10 y generó `package-lock.yml`. |
| Cinco tests genéricos | Se ejecutaron 12 pruebas genéricas. |
| Tres pruebas de dbt-expectations | Se ejecutaron tres pruebas para límites mínimos de `order_item_id`, `price` y `freight_value`. |
| Dos pruebas singulares | Se ejecutaron dos pruebas: importes no negativos y unicidad de pedido y artículo. |
| Modelos y columnas clave documentados | Se describieron los ocho modelos y las columnas seleccionadas en sus archivos YAML. |
| DAG con documentación | Se dispone de la captura de la generación previa; se regeneró la documentación de dbt después de incorporar las pruebas nuevas. |
| Todos los tests con `dbt build` | La ejecución sobre datos reales finalizó con **PASS=25, WARN=0, ERROR=0, SKIP=0**: ocho modelos y 17 pruebas. [Registro de la ejecución](evidencias/dbt_build_17_tests.txt). |

## Verificación del dashboard

En la revisión de Metabase se ejecutaron las cinco tarjetas de Olist y todas completaron su consulta. Los filtros de fecha y estado están conectados a las cinco tarjetas. Las tarjetas `Customer survey responses` y `Product breakdown` se retiraron del dashboard; las preguntas de ejemplo no se eliminaron de Metabase.

[Registro de la verificación del dashboard](evidencias/verificacion_dashboard.txt).

La prueba conjunta de BA y noviembre de 2017 mostró 250 pedidos en Pedidos por región y en Análisis de pedidos y entregas por región; Pedidos por estado sumó 243 entregados, 5 no disponibles y 2 enviados. Esas tres consultas SQL se ejecutaron con ambos parámetros. Para las otras dos tarjetas se verificó la conexión de los filtros y el estudiante confirmó visualmente que Pedidos por mes muestra 250 y el valor por categoría cambia.

## Antes de entregar

- Confirmar con el profesor si se aceptan los esquemas con el prefijo de Clase 7.
- Para mostrar la versión más reciente con imágenes, obtener nuevas capturas del flujo y del dashboard: las incluidas son anteriores; los registros de texto documentan las pruebas nuevas.
