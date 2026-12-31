# Clase 7 — Integración y visualización de datos Olist

**Facultad:** Facultad Politécnica, Universidad Nacional de Asunción<br />
**Programa:** Maestría en Inteligencia Artificial y Análisis de Datos<br />
**Asignatura:** Introducción a la Integración de Datos<br />
**Profesor:** Prof. Rodrigo Parra M.Sc.<br />
**Estudiante:** Miguel Angel Vera

## Entrega

Este repositorio reúne el trabajo de Clase 7, desde la carga del conjunto histórico de comercio electrónico Olist hasta su transformación, orquestación y visualización.

- **[Informe final con estructura IEEE — 3 páginas](clase7/Informe_final_IEEE_Clase7.pdf).**
- [Documentación paso a paso y capturas](clase7/DOCUMENTACION_COMPLETA.md).
- [Diccionario de la base de datos](clase7/DICCIONARIO_DATOS.md).
- [Estado de los requisitos y pruebas](clase7/ESTADO_ENTREGA.md).
- [Guion para la presentación en video](clase7/GUION_VIDEO_CLASE7.md).
- [Proyecto dbt: modelos y pruebas](clase7/dbt_olist/).
- [Flujo de Prefect](clase7/prefect_olist.py) y [scripts de preparación MySQL](clase7/mysql/).

## Recorrido del proyecto

CSV de Olist → MySQL en Docker → Airbyte → MotherDuck → dbt → Metabase. Prefect coordina la sincronización de Airbyte y la posterior ejecución de dbt.

Se verificaron seis tablas y 448.440 filas en conjunto. La última ejecución de dbt build registró **PASS=25**, que comprende ocho modelos y 17 pruebas, incluidas tres de dbt-expectations. Prefect registró una ejecución completada. El dashboard reúne cinco visualizaciones de Olist y dos filtros; ambos filtros están vinculados a las cinco tarjetas. Las consultas SQL de región, análisis regional y estado del pedido se probaron con los dos parámetros.

![Prueba de fecha y estado del cliente en el dashboard](clase7/evidencias/etapas/15_filtros_combinados.png)

Las capturas son evidencias de la ejecución observada. Las capturas anteriores pueden mostrar tarjetas de ejemplo ya retiradas; el detalle de las verificaciones se describe en el informe y en la documentación. Las direcciones localhost pertenecen al equipo de trabajo y no son necesarias para revisar este repositorio.

## Fuente

[Olist — Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Datos históricos, principalmente de 2016 a 2018.
