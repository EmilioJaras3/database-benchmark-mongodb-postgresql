# Medición de métricas en bases documentales: MongoDB frente a PostgreSQL JSONB bajo contención

**Universidad Politécnica de Chiapas · IT2iD · Bases de Datos en la Nube · 2026**

**EVA02 · Recuperación de Unidad 2**  
Luis Emilio Jara Sánchez · Tutor: Horacio Irán Solís Cisneros

**Objetivo.** Comparar de forma descriptiva la latencia, el rendimiento, el throttling de CPU, la memoria residente y el volcado a disco de dos agregaciones JSON en MongoDB y PostgreSQL JSONB bajo límites conjuntos de CPU y memoria.

**Resumen.** El [CSV final](../../results/matrix-final-20261118-full.csv) contiene las **108 corridas previstas**; **63** terminaron en `error`. La latencia de cola aumentó en varios contrastes a igual consulta y concurrencia, y los volcados confirmados se concentraron en PostgreSQL Q1. Sin telemetría CFS o RSS de PostgreSQL, con vaciados de caché documentados solo parcialmente y con CPU y memoria variando juntas, los resultados no sustentan una clasificación general de los motores. Las fuentes y sus identificadores se indican al final.

| Corridas registradas | `ok` | `spill` | `error` |
|---:|---:|---:|---:|
| 108 | 36 | 9 | 63 |

**Guía de lectura.** La sección 3 consolida los indicadores; la sección 4 explica los tres gráficos; la sección 6 responde M1–M3. El Anexo A conserva los estadísticos completos, los estados y los diagnósticos disponibles por repetición.

## 1. Especificaciones del host y del entorno Docker

| Motor | Imagen declarada | Modelo y configuración aprobada |
|---|---|---|
| MongoDB | `mongo:9.0.4` | Colección `orders` con WiredTiger; caché al 25 % de la RAM del perfil. |
| PostgreSQL | `postgres:18.6` | `orders(id UUID PRIMARY KEY, data JSONB)`; `shared_buffers` al 25 % de la RAM del perfil, `work_mem = 4MB`, `log_temp_files = 0`. |

| Perfil | CPU | RAM en Compose | Caché WiredTiger / `shared_buffers` |
|---|---:|---:|---:|
| `PROFILE_A_BASELINE` (A) | 4.0 | 4096m | 1024 MiB |
| `PROFILE_B_MEDIUM` (B) | 2.0 | 2048m | 512 MiB |
| `PROFILE_C_SEVERE` (C) | 1.0 | 1024m | 256 MiB |

El entorno declarado fue Docker en WSL2 con cgroups v2. Se configuró `mem_swappiness: 0`, pero su efecto no quedó verificado. El inventario del hardware del host (CPU, RAM y almacenamiento) y las versiones efectivas de WSL2 y Docker Engine quedaron **no capturados**. Los límites de la tabla corresponden a los contenedores, no al host físico.

**Indexación prevista (E005).** El playbook indica índices sobre `timestamp` y `order_id` en MongoDB y, en PostgreSQL, la clave primaria `id` y un B-tree sobre `timestamp` extraído de JSONB. El cargador PostgreSQL declara la clave y ese B-tree. No quedó un inventario efectivo de índices por corrida ni un plan que permita establecer cuáles se usaron.

## 2. Método de medición y verificación del baseline

Se validaron 108 claves únicas: 36 celdas (dos motores, tres perfiles, dos consultas y concurrencias de 1, 10 y 50 clientes) con tres repeticiones por celda. El dataset objetivo fue de 500 000 órdenes JSON anidadas por motor y perfil.

- **Q1 — Desanidar, filtrar y agrupar:** desanida ítems con precio mayor que 50, calcula `qty × price` y obtiene suma, promedio y conteo por país y categoría.
- **Q2 — Ordenar y seleccionar el Top-1000:** filtra órdenes completadas desde el 1 de enero de 2026 (UTC) y las ordena de mayor a menor por `payment.totals.total`. Se usó `allowDiskUse: false` en MongoDB y `work_mem = 4MB` en PostgreSQL. Las variantes alternativas del playbook de sesión (`allowDiskUse: true` y `work_mem = 64MB`) **no se ejecutaron** en la matriz aprobada.

El protocolo por repetición fue `sync` y `drop_caches`, 60 s de calentamiento, 300 s de medición y 60 s de enfriamiento. La telemetría se configuró con cAdvisor, Node Exporter y Prometheus con un intervalo de 1 s.

**Regla de medición (E003).** El QPS divide las consultas completadas dentro de la ventana entre los 300 s configurados. Los percentiles se calculan con los tiempos de esas consultas, medidos en el cliente hasta recuperar el resultado. Las consultas que terminan después del corte no se cuentan ni aportan latencia; eso por sí solo no cambia el estado a `error`. El throttling es la diferencia entre la primera y la última muestra del contador CFS, y el RSS es el máximo de las muestras disponibles, no un pico medido de forma continua.

**Baseline documentado (E002).** Se registró un chequeo de readiness por perfil. El chequeo exige 500 000 órdenes en ambos motores y disponibilidad de los exportadores, pero no compara el contenido de los datasets ni el estado inicial de la caché. Solo se documentaron **18 vaciados exitosos de 108 esperados**. La comparabilidad del baseline es parcial: las repeticiones sin confirmación no se clasifican como vaciados fallidos.

## 3. Resultados consolidados

| Motor | Corridas | `ok` | `spill` | `error` | Spill `true` | Spill `false` | Spill `unknown` |
|---|---:|---:|---:|---:|---:|---:|---:|
| MongoDB | 54 | 36 | 0 | 18 | 0 | 39 | 15 |
| PostgreSQL | 54 | 0 | 9 | 45 | 10 | 36 | 8 |
| Total | 108 | 36 | 9 | 63 | 10 | 75 | 23 |

El CSV (E001) deja vacíos los campos de spill que se muestran aquí como `unknown`. Una corrida PostgreSQL registró `disk_spill=true` y terminó en `error`, por lo que los 10 indicadores positivos no equivalen a los 9 estados `spill`. El runner también puede asignar `error` por telemetría faltante o spill desconocido; la etiqueta no demuestra por sí sola que falló la consulta (E003). No hay un estado `oom` registrado; esto no permite descartar OOM ni atribuirle los errores.

| Métrica | Observaciones MongoDB | Observaciones PostgreSQL |
|---|---:|---:|
| `throughput_qps` | 54/54 | 51/54 |
| `latency_p50_ms`, `latency_p95_ms`, `latency_p99_ms` | 39/54 por percentil | 34/54 por percentil |
| `cpu_throttled_seconds` | 54/54 | `not observed` |
| `max_rss_mb` | 54/54 | `not observed` |

**Celdas de referencia.** Las cifras son medianas de las repeticiones observadas en cada celda; los estados se cuentan sobre las tres repeticiones de la celda.

| Motor · perfil · consulta · clientes | QPS | P50 (ms) | P95 (ms) | P99 (ms) | CFS (s) | RSS (MiB) | Estado |
|---|---:|---:|---:|---:|---:|---:|---|
| MongoDB · A · Q1 · 1 | 0.287 | 3260.260 | 4220.786 | 5555.297 | 0.000 | 649.848 | 3 `ok` |
| PostgreSQL · A · Q1 · 1 | 0.073 | 12082.254 | 18058.248 | 19242.367 | `not observed` | `not observed` | 3 `spill` |
| MongoDB · C · Q1 · 10 | 0.000 | `not observed` | `not observed` | `not observed` | 1960.229 | 470.512 | 3 `error` |
| MongoDB · B · Q2 · 50 | 1.473 | 29603.344 | 41404.623 | 44289.723 | 1581.261 | 778.254 | 3 `ok` |
| MongoDB · C · Q2 · 50 | 0.573 | 61105.950 | 89319.045 | 98751.442 | 2005.785 | 549.793 | 3 `ok` |

El Anexo A conserva los valores por repetición, `n`, media, mediana y rango mín–máx de cada celda. `not observed` no equivale a cero: en MongoDB C/Q1 con 10 clientes sí se registró QPS cero, pero no se observaron percentiles de latencia. La mediana de los P99 de cada corrida no es el P99 de todas las consultas agrupadas. Se conserva el nombre `max_rss_mb`; al dividir los bytes entre 1024², los valores representan MiB.

En una corrida con cierre forzado, el runner puede registrar QPS cero al descartar resultados de los procesos. Ese cero no prueba que el servidor no haya ejecutado consultas.

## 4. Análisis gráfico

Los gráficos (E004, derivados de E001) incluyen solo métricas numéricas observadas. Cada punto de P99 y RSS representa la media de las repeticiones disponibles en una celda; cada marca de la dispersión representa una corrida con ambos valores observados. No se imputaron valores faltantes.

### P99 frente a concurrencia

El gráfico contiene 26 puntos. En MongoDB no se observó P99 para A/Q2 con 10 y 50 clientes, B/Q1 con 50 ni C/Q1 con 10 y 50. En PostgreSQL faltan B/Q1 y C/Q1 con 10 y 50, y C/Q2 con 50. A/Q1 con 50 clientes en MongoDB y los puntos observados de PostgreSQL Q2 corresponden a corridas `error`; una latencia visible no demuestra que la corrida haya sido exitosa.

![P99 vs concurrencia](figures/p99-vs-concurrency.svg)

### Throttling frente a QPS

Los 54 pares observados son de MongoDB, incluidos los `error` con QPS cero. PostgreSQL no tiene pares observados. En MongoDB Q1 con 10 clientes, el throttling mediano sube de 1026.040 s (A) a 1960.229 s (C) y el QPS mediano baja de 0.437 a 0.000; las tres corridas en C terminan en `error`. La asociación no identifica por sí sola la causa.

![Throttling vs QPS](figures/throttling-vs-qps.svg)

### Curva RSS

Los 18 puntos corresponden a MongoDB. En Q1 del perfil A, el RSS medio aumenta con la concurrencia, pero la celda de 50 clientes contiene únicamente corridas `error`. PostgreSQL no tiene observaciones de RSS y, por tanto, no aparece en la curva.

![Curva RSS](figures/rss-vs-concurrency.svg)

## 5. Planes de ejecución
No se suministraron artefactos MongoDB `explain("executionStats")` ni PostgreSQL `EXPLAIN ANALYZE BUFFERS`; por lo tanto, los planes quedan **no capturados**. No se generaron consultas adicionales ni se inventaron planes.

## 6. Interpretación técnica: M1, M2 y M3

### M1. ¿Cómo cambian P95 y P99 al restringir CPU y memoria?

Las cifras de la tabla son medianas por celda en ms. Cada par indica P95 / P99. Para reproducirlo en E001, filtrar por `engine`, `profile`, `query_id` y `concurrency`, y tomar la mediana de los valores observados para `run_number` 1 a 3. El Anexo A indica el número de observaciones de cada estadístico.

| Motor, consulta y clientes | Perfil A | Perfil B | Perfil C |
|---|---:|---:|---:|
| MongoDB, Q1, 1 | 4220.786 / 5555.297 | 8792.313 / 10352.084 | 6727.319 / 7971.319 |
| PostgreSQL, Q1, 1 | 18058.248 / 19242.367 | 21881.856 / 22840.940 | 40332.837 / 40347.779 |
| MongoDB, Q2, 50 | `not observed` | 41404.623 / 44289.723 | 89319.045 / 98751.442 |

En MongoDB Q1 con un cliente, ambos percentiles empeoran frente al baseline, pero el aumento no es monotónico. En PostgreSQL Q1 con un cliente, P95 y P99 aumentan al pasar de A a B y de B a C; hay corridas `spill` en los tres perfiles y una en `error` en C. En MongoDB Q2 con 50 clientes, ambos percentiles aumentan de B a C, con las tres repeticiones `ok` en cada perfil; A no tiene latencias observadas. Como la CPU y la memoria cambian juntas, la matriz no permite atribuir el aumento a uno solo de esos recursos.

### M2. ¿Qué motor usa mejor los buffers antes de volcar a disco o fallar?

No se puede determinar con esta matriz. Los 10 `disk_spill=true` corresponden a PostgreSQL Q1: tres en A con un cliente, tres en B con un cliente, dos en B con 10 clientes y dos en C con un cliente. Nueve terminaron en `spill` y una en `error`. PostgreSQL Q2 tuvo 24 indicadores `false` y tres vacíos; las 27 corridas terminaron en `error`. MongoDB tuvo 39 `false`, 15 vacíos y ningún `true` observado. La cobertura desigual, la configuración distinta de Q2 y la ausencia de planes impiden comparar la eficiencia interna de buffers o atribuir los errores a OOM.

### M3. ¿Cuál fue la huella de CPU y memoria por cada 1 000 documentos procesados?

MongoDB registró throttling de 0 a 2026.670280 s y RSS pico de 436.629 a 885.582 MiB. Ambas métricas quedaron `not observed` para PostgreSQL. Los segundos de throttling no equivalen a CPU consumida, y el RSS pico no equivale a memoria de buffers. No se registró cuántos documentos procesó efectivamente cada corrida; las 500 000 órdenes cargadas no constituyen ese denominador. Por tanto, no se puede calcular una huella comparable por cada 1 000 documentos procesados.

## 7. Recomendaciones técnicas para despliegues documentales en la nube

1. **Completar la evidencia.** Capturar inventario, versiones efectivas, límites cgroup, planes y telemetría comparable de los dos motores. Asociar a cada corrida el resultado del vaciado, documentos procesados, uso efectivo de CPU, RSS y evidencia de temporales u OOM.
2. **Separar los efectos.** Variar CPU y memoria de forma independiente y evaluar las variantes de Q2 que no se probaron como un experimento separado, sin modificar esta matriz.
3. **Dimensionar con una carga representativa.** El dataset sintético no representa por sí solo las distribuciones, escrituras ni concurrencia de producción. Comparar P95/P99, QPS de consultas completadas, tasa de error, costo y margen de memoria y almacenamiento temporal contra objetivos de servicio de un despliegue documental real.

## Fuentes y trazabilidad

| ID | Fuente | Qué permite verificar |
|---|---|---|
| E001 | [CSV de la matriz final](../../results/matrix-final-20261118-full.csv) | Métricas, estados y spill por corrida; clave `engine`, `profile`, `query_id`, `concurrency`, `run_number`. Fuente numérica de M1–M3. |
| E002 | [Log parcial del runner](../../results/pg-run-20261118.log); informe base `85fc260` | Readiness, vaciados documentados y diagnósticos; inventario y planes no capturados. |
| E003 | [Decisiones aprobadas](../../docs/decisiones.md), [Compose](../../docker-compose.yml), [consultas](../../queries/), [cargador PostgreSQL](../../load_postgresql_data.py) y [runner](../../benchmark_runner.py) | Configuración declarada y definición de las mediciones. No acredita la ejecución de cada paso. |
| E004 | [SVG de la sección 4](figures/) y [código de generación](../../phase4_pipeline.py) | Transformación de datos para visualización; no constituye una fuente de resultados independiente del CSV. |
| E005 | [Playbook del profesor](../../docs/playbook.pdf), páginas 1 y 4, y [presentación de la sesión](../../docs/playbook_sesion.pdf), páginas 7 y 10–11 | Preguntas M1–M3, indexación prevista, siete secciones y evidencia requerida. No es una fuente de resultados. |

**Apoyo editorial.** Se utilizó `scientific-writing` para revisar la trazabilidad y la consistencia del texto, no para obtener mediciones. Referencia de la herramienta: Kassis, T., Agarwal, V., He, Y., Patel, D., y Brueckner, A. M. (2026). Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. [arXiv:2609.00065](https://doi.org/10.48550/arXiv.2609.00065).

## Checklist de entrega

Verificación local; la presencia actual de estos archivos en el [repositorio de GitHub](https://github.com/EmilioJaras3/database-benchmark-mongodb-postgresql) no se pudo confirmar mediante acceso público. Para evaluar esta revisión, abra el PDF incluido en el ZIP. El commit 85fc260 es la base, no esta versión del informe.

| Entregable | Verificación |
|---|---|
| Código | `docker-compose.yml`, generador, cargadores MongoDB/PostgreSQL, `benchmark_runner.py`, `queries/` y `run_benchmarks.sh`, versionados localmente. |
| CSV | `matrix-final-20261118-full.csv`, 108 filas de datos y tres repeticiones por celda. |
| Gráficos SVG | P99, throttling frente a QPS y curva RSS, incluidos en la sección 4. |
| Registros de spill/OOM | El CSV y el Anexo A conservan indicadores y diagnósticos. Se verificó un [registro parcial del runner](../../results/pg-run-20261118.log), no un juego de capturas o logs nativos que permita auditar cada spill u OOM. |
| Planes e inventario del host | No capturados. No se pueden usar para explicar el cuello de botella ni la comparabilidad del entorno. |
| PDF | `output/pdf/phase4-final-report-20261121.pdf`, versión de entrega. |

## Anexo A. Estadísticos y estados por repetición

Tablas detalladas del CSV final (E001). Se muestran las tres repeticiones por celda y los estadísticos sobre valores observados, seguidos de los estados, la evidencia de spill y los diagnósticos disponibles.

| Engine | Profile | Query | Concurrency | Metric | Unit | Runs 1 / 2 / 3 | n | Mean | Median | Min-max |
|---|---|---|---:|---|---|---|---:|---:|---:|---|
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | throughput_qps | queries/s | 0.263 / 0.287 / 0.300 | 3 | 0.283 | 0.287 | 0.263-0.300 |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | latency_p50_ms | ms | 3619.336 / 3260.260 / 3174.468 | 3 | 3351.355 | 3260.260 | 3174.468-3619.336 |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | latency_p95_ms | ms | 5686.929 / 4220.786 / 3848.079 | 3 | 4585.265 | 4220.786 | 3848.079-5686.929 |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | latency_p99_ms | ms | 7030.232 / 5555.297 / 4610.715 | 3 | 5732.081 | 5555.297 | 4610.715-7030.232 |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | cpu_throttled_seconds | s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | max_rss_mb | MiB | 647.234 / 649.848 / 651.508 | 3 | 649.530 | 649.848 | 647.234-651.508 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | throughput_qps | queries/s | 0.450 / 0.437 / 0.433 | 3 | 0.440 | 0.437 | 0.433-0.450 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | latency_p50_ms | ms | 19723.766 / 20944.729 / 21662.796 | 3 | 20777.097 | 20944.729 | 19723.766-21662.796 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | latency_p95_ms | ms | 24314.625 / 26601.160 / 27411.737 | 3 | 26109.174 | 26601.160 | 24314.625-27411.737 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | latency_p99_ms | ms | 25386.894 / 28466.395 / 30268.444 | 3 | 28040.578 | 28466.395 | 25386.894-30268.444 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | cpu_throttled_seconds | s | 1029.148 / 1026.040 / 993.852 | 3 | 1016.346 | 1026.040 | 993.852-1029.148 |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | max_rss_mb | MiB | 692.664 / 690.652 / 690.910 | 3 | 691.409 | 690.910 | 690.652-692.664 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | throughput_qps | queries/s | 0.013 / 0.027 / 0.010 | 3 | 0.017 | 0.013 | 0.010-0.027 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | latency_p50_ms | ms | 133363.582 / 102664.485 / 109101.537 | 3 | 115043.201 | 109101.537 | 102664.485-133363.582 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | latency_p95_ms | ms | 144931.407 / 107609.604 / 128705.978 | 3 | 127082.330 | 128705.978 | 107609.604-144931.407 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | latency_p99_ms | ms | 146338.856 / 107704.154 / 130448.595 | 3 | 128163.868 | 130448.595 | 107704.154-146338.856 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | cpu_throttled_seconds | s | 1010.922 / 1027.371 / 958.506 | 3 | 998.933 | 1010.922 | 958.506-1027.371 |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | max_rss_mb | MiB | 854.793 / 859.992 / 866.410 | 3 | 860.398 | 859.992 | 854.793-866.410 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | throughput_qps | queries/s | 1.077 / 1.870 / 1.950 | 3 | 1.632 | 1.870 | 1.077-1.950 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | latency_p50_ms | ms | 762.047 / 443.394 / 469.420 | 3 | 558.287 | 469.420 | 443.394-762.047 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | latency_p95_ms | ms | 1856.153 / 1016.713 / 795.094 | 3 | 1222.653 | 1016.713 | 795.094-1856.153 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | latency_p99_ms | ms | 2337.548 / 1655.661 / 1035.641 | 3 | 1676.283 | 1655.661 | 1035.641-2337.548 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | cpu_throttled_seconds | s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | max_rss_mb | MiB | 640.062 / 645.168 / 646.914 | 3 | 644.048 | 645.168 | 640.062-646.914 |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | cpu_throttled_seconds | s | 944.402 / 973.642 / 950.775 | 3 | 956.273 | 950.775 | 944.402-973.642 |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | max_rss_mb | MiB | 660.574 / 662.961 / 663.086 | 3 | 662.207 | 662.961 | 660.574-663.086 |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | cpu_throttled_seconds | s | 816.904 / 785.304 / 928.758 | 3 | 843.656 | 816.904 | 785.304-928.758 |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | max_rss_mb | MiB | 727.957 / 729.711 / 730.277 | 3 | 729.315 | 729.711 | 727.957-730.277 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | throughput_qps | queries/s | 0.140 / 0.147 / 0.160 | 3 | 0.149 | 0.147 | 0.140-0.160 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | latency_p50_ms | ms | 6538.254 / 6320.232 / 5954.113 | 3 | 6270.866 | 6320.232 | 5954.113-6538.254 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | latency_p95_ms | ms | 9537.010 / 8792.313 / 7490.650 | 3 | 8606.658 | 8792.313 | 7490.650-9537.010 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | latency_p99_ms | ms | 10352.084 / 10510.248 / 9339.128 | 3 | 10067.153 | 10352.084 | 9339.128-10510.248 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | cpu_throttled_seconds | s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | max_rss_mb | MiB | 644.711 / 681.324 / 708.387 | 3 | 678.141 | 681.324 | 644.711-708.387 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | throughput_qps | queries/s | 0.137 / 0.133 / 0.167 | 3 | 0.146 | 0.137 | 0.133-0.167 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | latency_p50_ms | ms | 52279.310 / 54717.777 / 46995.711 | 3 | 51330.933 | 52279.310 | 46995.711-54717.777 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | latency_p95_ms | ms | 57218.337 / 61046.407 / 51630.848 | 3 | 56631.864 | 57218.337 | 51630.848-61046.407 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | latency_p99_ms | ms | 59485.487 / 64084.471 / 53279.449 | 3 | 58949.802 | 59485.487 | 53279.449-64084.471 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | cpu_throttled_seconds | s | 1583.061 / 1671.234 / 1711.959 | 3 | 1655.418 | 1671.234 | 1583.061-1711.959 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | max_rss_mb | MiB | 708.578 / 692.895 / 669.000 | 3 | 690.158 | 692.895 | 669.000-708.578 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | cpu_throttled_seconds | s | 1691.171 / 1696.135 / 1708.896 | 3 | 1698.734 | 1696.135 | 1691.171-1708.896 |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | max_rss_mb | MiB | 771.871 / 777.770 / 774.145 | 3 | 774.595 | 774.145 | 771.871-777.770 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | throughput_qps | queries/s | 1.547 / 0.730 / 1.033 | 3 | 1.103 | 1.033 | 0.730-1.547 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | latency_p50_ms | ms | 572.383 / 855.608 / 937.731 | 3 | 788.574 | 855.608 | 572.383-937.731 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | latency_p95_ms | ms | 1095.209 / 2802.913 / 1165.456 | 3 | 1687.859 | 1165.456 | 1095.209-2802.913 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | latency_p99_ms | ms | 1485.987 / 8362.406 / 1350.472 | 3 | 3732.955 | 1485.987 | 1350.472-8362.406 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | cpu_throttled_seconds | s | 0.199 / 0.000 / 0.000 | 3 | 0.066 | 0.000 | 0.000-0.199 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | max_rss_mb | MiB | 807.469 / 756.559 / 885.582 | 3 | 816.537 | 807.469 | 756.559-885.582 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | throughput_qps | queries/s | 1.700 / 1.767 / 1.673 | 3 | 1.713 | 1.700 | 1.673-1.767 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | latency_p50_ms | ms | 5622.945 / 5594.382 / 5606.427 | 3 | 5607.918 | 5606.427 | 5594.382-5622.945 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | latency_p95_ms | ms | 6988.653 / 6317.638 / 7621.019 | 3 | 6975.770 | 6988.653 | 6317.638-7621.019 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | latency_p99_ms | ms | 7885.856 / 6806.214 / 9810.440 | 3 | 8167.503 | 7885.856 | 6806.214-9810.440 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | cpu_throttled_seconds | s | 1477.960 / 1515.938 / 1482.180 | 3 | 1492.026 | 1482.180 | 1477.960-1515.938 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | max_rss_mb | MiB | 722.043 / 698.891 / 699.594 | 3 | 706.843 | 699.594 | 698.891-722.043 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | throughput_qps | queries/s | 1.430 / 1.473 / 1.477 | 3 | 1.460 | 1.473 | 1.430-1.477 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | latency_p50_ms | ms | 27693.280 / 30105.440 / 29603.344 | 3 | 29134.021 | 29603.344 | 27693.280-30105.440 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | latency_p95_ms | ms | 50458.672 / 40196.497 / 41404.623 | 3 | 44019.931 | 41404.623 | 40196.497-50458.672 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | latency_p99_ms | ms | 63043.388 / 44289.723 / 44252.747 | 3 | 50528.619 | 44289.723 | 44252.747-63043.388 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | cpu_throttled_seconds | s | 1530.418 / 1591.809 / 1581.261 | 3 | 1567.829 | 1581.261 | 1530.418-1591.809 |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | max_rss_mb | MiB | 783.586 / 774.812 / 778.254 | 3 | 778.884 | 778.254 | 774.812-783.586 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | throughput_qps | queries/s | 0.167 / 0.167 / 0.167 | 3 | 0.167 | 0.167 | 0.167-0.167 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | latency_p50_ms | ms | 5807.718 / 5782.639 / 5804.127 | 3 | 5798.161 | 5804.127 | 5782.639-5807.718 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | latency_p95_ms | ms | 6927.952 / 6727.319 / 6216.389 | 3 | 6623.887 | 6727.319 | 6216.389-6927.952 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | latency_p99_ms | ms | 7971.319 / 8126.834 / 6591.087 | 3 | 7563.080 | 7971.319 | 6591.087-8126.834 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | cpu_throttled_seconds | s | 0.687 / 0.333 / 0.597 | 3 | 0.539 | 0.597 | 0.333-0.687 |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | max_rss_mb | MiB | 464.332 / 535.426 / 545.008 | 3 | 514.922 | 535.426 | 464.332-545.008 |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | cpu_throttled_seconds | s | 1960.229 / 1959.027 / 2019.657 | 3 | 1979.638 | 1960.229 | 1959.027-2019.657 |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | max_rss_mb | MiB | 547.473 / 470.512 / 436.629 | 3 | 484.871 | 470.512 | 436.629-547.473 |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | cpu_throttled_seconds | s | 2017.354 / 2008.441 / 2026.670 | 3 | 2017.488 | 2017.354 | 2008.441-2026.670 |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | max_rss_mb | MiB | 558.430 / 586.340 / 586.375 | 3 | 577.048 | 586.340 | 558.430-586.375 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | throughput_qps | queries/s | 0.893 / 0.913 / 0.890 | 3 | 0.899 | 0.893 | 0.890-0.913 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | latency_p50_ms | ms | 1075.973 / 1074.890 / 1095.176 | 3 | 1082.013 | 1075.973 | 1074.890-1095.176 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | latency_p95_ms | ms | 1364.277 / 1251.138 / 1298.936 | 3 | 1304.784 | 1298.936 | 1251.138-1364.277 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | latency_p99_ms | ms | 1648.194 / 1359.437 / 1693.443 | 3 | 1567.025 | 1648.194 | 1359.437-1693.443 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | cpu_throttled_seconds | s | 1.094 / 0.638 / 1.269 | 3 | 1.000 | 1.094 | 0.638-1.269 |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | max_rss_mb | MiB | 612.023 / 590.215 / 583.316 | 3 | 595.185 | 590.215 | 583.316-612.023 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | throughput_qps | queries/s | 0.897 / 0.883 / 0.897 | 3 | 0.892 | 0.897 | 0.883-0.897 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | latency_p50_ms | ms | 10518.289 / 10600.194 / 10591.435 | 3 | 10569.973 | 10591.435 | 10518.289-10600.194 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | latency_p95_ms | ms | 11004.583 / 11611.658 / 11646.617 | 3 | 11420.953 | 11611.658 | 11004.583-11646.617 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | latency_p99_ms | ms | 11635.246 / 16951.326 / 13143.285 | 3 | 13909.952 | 13143.285 | 11635.246-16951.326 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | cpu_throttled_seconds | s | 1824.817 / 1770.485 / 1798.506 | 3 | 1797.936 | 1798.506 | 1770.485-1824.817 |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | max_rss_mb | MiB | 549.043 / 517.355 / 489.484 | 3 | 518.627 | 517.355 | 489.484-549.043 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | throughput_qps | queries/s | 0.570 / 0.573 / 0.583 | 3 | 0.576 | 0.573 | 0.570-0.583 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | latency_p50_ms | ms | 60508.448 / 64141.984 / 61105.950 | 3 | 61918.794 | 61105.950 | 60508.448-64141.984 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | latency_p95_ms | ms | 107948.792 / 89319.045 / 76665.611 | 3 | 91311.149 | 89319.045 | 76665.611-107948.792 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | latency_p99_ms | ms | 126369.043 / 98751.442 / 86319.003 | 3 | 103813.163 | 98751.442 | 86319.003-126369.043 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | cpu_throttled_seconds | s | 1996.098 / 2005.785 / 2022.432 | 3 | 2008.105 | 2005.785 | 1996.098-2022.432 |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | max_rss_mb | MiB | 550.086 / 549.793 / 542.539 | 3 | 547.473 | 549.793 | 542.539-550.086 |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | throughput_qps | queries/s | 0.107 / 0.067 / 0.073 | 3 | 0.082 | 0.073 | 0.067-0.107 |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | latency_p50_ms | ms | 7913.978 / 12788.039 / 12082.254 | 3 | 10928.090 | 12082.254 | 7913.978-12788.039 |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | latency_p95_ms | ms | 15406.382 / 20186.448 / 18058.248 | 3 | 17883.693 | 18058.248 | 15406.382-20186.448 |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | latency_p99_ms | ms | 18994.886 / 22457.241 / 19242.367 | 3 | 20231.498 | 19242.367 | 18994.886-22457.241 |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | throughput_qps | queries/s | 0.000 / 0.013 / 0.000 | 3 | 0.004 | 0.000 | 0.000-0.013 |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | latency_p50_ms | ms | not observed / 31015.698 / not observed | 1 | 31015.698 | 31015.698 | 31015.698-31015.698 |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | latency_p95_ms | ms | not observed / 66819.278 / not observed | 1 | 66819.278 | 66819.278 | 66819.278-66819.278 |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | latency_p99_ms | ms | not observed / 71678.511 / not observed | 1 | 71678.511 | 71678.511 | 71678.511-71678.511 |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | throughput_qps | queries/s | 0.120 / 0.577 / 0.503 | 3 | 0.400 | 0.503 | 0.120-0.577 |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | latency_p50_ms | ms | 107244.626 / 68203.464 / 86204.492 | 3 | 87217.527 | 86204.492 | 68203.464-107244.626 |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | latency_p95_ms | ms | 205677.888 / 73986.132 / 96543.293 | 3 | 125402.438 | 96543.293 | 73986.132-205677.888 |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | latency_p99_ms | ms | 214634.657 / 76088.254 / 101066.994 | 3 | 130596.635 | 101066.994 | 76088.254-214634.657 |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | throughput_qps | queries/s | 1.117 / 1.017 / 1.000 | 3 | 1.044 | 1.017 | 1.000-1.117 |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | latency_p50_ms | ms | 881.647 / 951.445 / 926.282 | 3 | 919.791 | 926.282 | 881.647-951.445 |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | latency_p95_ms | ms | 998.085 / 1270.357 / 1326.571 | 3 | 1198.338 | 1270.357 | 998.085-1326.571 |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | latency_p99_ms | ms | 1159.680 / 1375.933 / 1396.943 | 3 | 1310.852 | 1375.933 | 1159.680-1396.943 |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | throughput_qps | queries/s | 1.640 / 1.693 / 1.697 | 3 | 1.677 | 1.693 | 1.640-1.697 |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | latency_p50_ms | ms | 5285.210 / 4836.615 / 4955.630 | 3 | 5025.818 | 4955.630 | 4836.615-5285.210 |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | latency_p95_ms | ms | 10296.627 / 10407.853 / 9793.843 | 3 | 10166.108 | 10296.627 | 9793.843-10407.853 |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | latency_p99_ms | ms | 13312.320 / 15368.796 / 12932.824 | 3 | 13871.313 | 13312.320 | 12932.824-15368.796 |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | throughput_qps | queries/s | 1.767 / 1.637 / 1.757 | 3 | 1.720 | 1.757 | 1.637-1.767 |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | latency_p50_ms | ms | 26387.886 / 27706.744 / 27273.472 | 3 | 27122.701 | 27273.472 | 26387.886-27706.744 |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | latency_p95_ms | ms | 33770.982 / 38464.761 / 38185.775 | 3 | 36807.173 | 38185.775 | 33770.982-38464.761 |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | latency_p99_ms | ms | 37772.680 / 42247.543 / 42682.977 | 3 | 40901.067 | 42247.543 | 37772.680-42682.977 |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | throughput_qps | queries/s | 0.060 / 0.060 / 0.063 | 3 | 0.061 | 0.060 | 0.060-0.063 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | latency_p50_ms | ms | 15473.630 / 13957.382 / 14234.955 | 3 | 14555.322 | 14234.955 | 13957.382-15473.630 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | latency_p95_ms | ms | 22583.018 / 21881.856 / 16915.786 | 3 | 20460.220 | 21881.856 | 16915.786-22583.018 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | latency_p99_ms | ms | 22840.940 / 22999.351 / 19860.124 | 3 | 21900.138 | 22840.940 | 19860.124-22999.351 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / not observed | 2 | 0.000 | 0.000 | 0.000-0.000 |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | throughput_qps | queries/s | not observed / 0.000 / 1.280 | 2 | 0.640 | 0.640 | 0.000-1.280 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | latency_p50_ms | ms | not observed / not observed / 751.412 | 1 | 751.412 | 751.412 | 751.412-751.412 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | latency_p95_ms | ms | not observed / not observed / 990.642 | 1 | 990.642 | 990.642 | 990.642-990.642 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | latency_p99_ms | ms | not observed / not observed / 1160.847 | 1 | 1160.847 | 1160.847 | 1160.847-1160.847 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | throughput_qps | queries/s | 0.837 / 0.647 / 0.840 | 3 | 0.774 | 0.837 | 0.647-0.840 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | latency_p50_ms | ms | 9409.670 / 11310.849 / 10087.936 | 3 | 10269.485 | 10087.936 | 9409.670-11310.849 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | latency_p95_ms | ms | 22143.179 / 24732.966 / 20050.502 | 3 | 22308.882 | 22143.179 | 20050.502-24732.966 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | latency_p99_ms | ms | 24855.352 / 25906.665 / 22659.528 | 3 | 24473.848 | 24855.352 | 22659.528-25906.665 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | throughput_qps | queries/s | 0.703 / 0.863 / 0.883 | 3 | 0.817 | 0.863 | 0.703-0.883 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | latency_p50_ms | ms | 46770.649 / 42414.200 / 49986.186 | 3 | 46390.345 | 46770.649 | 42414.200-49986.186 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | latency_p95_ms | ms | 99388.547 / 64394.214 / 62199.905 | 3 | 75327.555 | 64394.214 | 62199.905-99388.547 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | latency_p99_ms | ms | 100780.110 / 75724.381 / 69877.457 | 3 | 82127.316 | 75724.381 | 69877.457-100780.110 |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | throughput_qps | queries/s | 0.033 / 0.027 / 0.017 | 3 | 0.026 | 0.027 | 0.017-0.033 |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | latency_p50_ms | ms | 32172.152 / 32878.108 / 50004.503 | 3 | 38351.588 | 32878.108 | 32172.152-50004.503 |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | latency_p95_ms | ms | 38220.368 / 40332.837 / 72565.638 | 3 | 50372.948 | 40332.837 | 38220.368-72565.638 |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | latency_p99_ms | ms | 38933.558 / 40347.779 / 75500.636 | 3 | 51593.991 | 40347.779 | 38933.558-75500.636 |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / 0.000 | 3 | 0.000 | 0.000 | 0.000-0.000 |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | throughput_qps | queries/s | 0.000 / 0.200 / 0.213 | 3 | 0.138 | 0.200 | 0.000-0.213 |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | latency_p50_ms | ms | not observed / 4410.407 / 4538.386 | 2 | 4474.397 | 4474.397 | 4410.407-4538.386 |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | latency_p95_ms | ms | not observed / 7483.220 / 5834.591 | 2 | 6658.906 | 6658.906 | 5834.591-7483.220 |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | latency_p99_ms | ms | not observed / 8068.836 / 6206.041 | 2 | 7137.439 | 7137.439 | 6206.041-8068.836 |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | throughput_qps | queries/s | 0.103 / 0.113 / 0.137 | 3 | 0.118 | 0.113 | 0.103-0.137 |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | latency_p50_ms | ms | 50223.634 / 49814.899 / 42304.696 | 3 | 47447.743 | 49814.899 | 42304.696-50223.634 |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | latency_p95_ms | ms | 116996.212 / 109220.349 / 82837.470 | 3 | 103018.010 | 109220.349 | 82837.470-116996.212 |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | latency_p99_ms | ms | 119866.925 / 111610.628 / 88813.021 | 3 | 106763.525 | 111610.628 | 88813.021-119866.925 |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | throughput_qps | queries/s | 0.000 / 0.000 / not observed | 2 | 0.000 | 0.000 | 0.000-0.000 |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | latency_p50_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | latency_p95_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | latency_p99_ms | ms | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | cpu_throttled_seconds | s | not observed / not observed / not observed | 0 | not observed | not observed | not observed |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | max_rss_mb | MiB | not observed / not observed / not observed | 0 | not observed | not observed | not observed |

### Estado y spill por corrida
| Engine | Profile | Query | Concurrency | Run | Status | Spill observed |
|---|---|---|---:|---:|---|---|
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | 1 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | 2 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 1 | 3 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | 1 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | 2 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 10 | 3 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | 1 | error | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | 2 | error | false |
| mongodb | PROFILE_A_BASELINE | Q1 | 50 | 3 | error | false |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | 1 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | 2 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q2 | 1 | 3 | ok | false |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | 1 | error | unknown |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | 2 | error | unknown |
| mongodb | PROFILE_A_BASELINE | Q2 | 10 | 3 | error | unknown |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | 1 | error | unknown |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | 2 | error | unknown |
| mongodb | PROFILE_A_BASELINE | Q2 | 50 | 3 | error | unknown |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | 1 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | 2 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 1 | 3 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | 1 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | 2 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 10 | 3 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | 1 | error | unknown |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | 2 | error | unknown |
| mongodb | PROFILE_B_MEDIUM | Q1 | 50 | 3 | error | unknown |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | 1 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | 2 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 1 | 3 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | 1 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | 2 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 10 | 3 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | 1 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | 2 | ok | false |
| mongodb | PROFILE_B_MEDIUM | Q2 | 50 | 3 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | 1 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | 2 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q1 | 1 | 3 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | 1 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | 2 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q1 | 10 | 3 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | 1 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | 2 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q1 | 50 | 3 | error | unknown |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | 1 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | 2 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 1 | 3 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | 1 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | 2 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 10 | 3 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | 1 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | 2 | ok | false |
| mongodb | PROFILE_C_SEVERE | Q2 | 50 | 3 | ok | false |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | 1 | spill | true |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | 2 | spill | true |
| postgresql | PROFILE_A_BASELINE | Q1 | 1 | 3 | spill | true |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | 1 | error | unknown |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | 2 | error | unknown |
| postgresql | PROFILE_A_BASELINE | Q1 | 10 | 3 | error | unknown |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | 1 | error | false |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | 2 | error | false |
| postgresql | PROFILE_A_BASELINE | Q1 | 50 | 3 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | 1 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | 2 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 1 | 3 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | 1 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | 2 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 10 | 3 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | 1 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | 2 | error | false |
| postgresql | PROFILE_A_BASELINE | Q2 | 50 | 3 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | 1 | spill | true |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | 2 | spill | true |
| postgresql | PROFILE_B_MEDIUM | Q1 | 1 | 3 | spill | true |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | 1 | error | unknown |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | 2 | spill | true |
| postgresql | PROFILE_B_MEDIUM | Q1 | 10 | 3 | error | true |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | 1 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | 2 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q1 | 50 | 3 | error | unknown |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | 1 | error | unknown |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | 2 | error | unknown |
| postgresql | PROFILE_B_MEDIUM | Q2 | 1 | 3 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | 1 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | 2 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 10 | 3 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | 1 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | 2 | error | false |
| postgresql | PROFILE_B_MEDIUM | Q2 | 50 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | 1 | spill | true |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | 2 | spill | true |
| postgresql | PROFILE_C_SEVERE | Q1 | 1 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | 1 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | 2 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 10 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | 1 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | 2 | error | false |
| postgresql | PROFILE_C_SEVERE | Q1 | 50 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | 1 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | 2 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 1 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | 1 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | 2 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 10 | 3 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | 1 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | 2 | error | false |
| postgresql | PROFILE_C_SEVERE | Q2 | 50 | 3 | error | unknown |

### Diagnósticos registrados por el runner
- `postgresql PROFILE_C_SEVERE Q1 concurrency=1 run=3: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=10 run=1: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=10 run=2: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=10 run=3: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=50 run=1: cpu_telemetry_missing,rss_telemetry_missing,worker_query_failed`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=50 run=2: cpu_telemetry_missing,rss_telemetry_missing,worker_query_failed`
- `postgresql PROFILE_C_SEVERE Q1 concurrency=50 run=3: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=1 run=1: cpu_telemetry_missing,rss_telemetry_missing,worker_query_failed`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=1 run=2: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=1 run=3: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=10 run=1: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=10 run=2: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=10 run=3: cpu_telemetry_missing,rss_telemetry_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=50 run=1: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=50 run=2: cpu_telemetry_missing,rss_telemetry_missing,worker_forced_shutdown,worker_result_missing`
- `postgresql PROFILE_C_SEVERE Q2 concurrency=50 run=3: worker_forced_shutdown,worker_readiness_timeout,worker_unreaped`


## Anexo B. Evidencia histórica recuperada

Se contrastaron seis logs intermedios de PostgreSQL con el CSV final por motor, perfil, consulta, concurrencia y repetición. Coinciden 20 claves únicas: 6 en A (3 spill, 3 error) y 14 en B (4 spill, 10 error). Son corridas ya incluidas en la matriz, no mediciones nuevas.

Los registros documentan cierres inesperados de conexión, errores de entrada/salida, telemetría faltante y vaciados de caché completados. task-1398.log registra un fallo de lectura de bloques; task-1477.log registra un cierre forzado de un proceso del runner.

Los estados corroboran el registro del runner, no la causa raíz ni un OOM. No se suman mensajes de vaciado a los 18 del log parcial citado en la sección 2 sin verificar su correspondencia y posibles reintentos. No se recuperaron planes ni inventario del host.

El cuadro identifica los logs locales de origen sin adjuntar su contenido. A = PROFILE_A_BASELINE; B = PROFILE_B_MEDIUM.

| Perfil | Consulta | Clientes | Rep. | Estado CSV | ID de task-N.log |
|---|---|---:|---:|---|---|
| A | Q1 | 1 | 1 | spill | 1093 |
| A | Q1 | 1 | 2 | spill | 1093 |
| A | Q1 | 1 | 3 | spill | 1093 |
| A | Q1 | 10 | 1 | error | 1093 |
| A | Q1 | 10 | 2 | error | 1211 |
| A | Q1 | 10 | 3 | error | 1281 |
| B | Q1 | 1 | 1 | spill | 1398 |
| B | Q1 | 1 | 2 | spill | 1398 |
| B | Q1 | 1 | 3 | spill | 1398 |
| B | Q1 | 10 | 1 | error | 1398 |
| B | Q1 | 10 | 2 | spill | 1477 |
| B | Q1 | 10 | 3 | error | 1477 |
| B | Q1 | 50 | 1 | error | 1477 |
| B | Q2 | 1 | 3 | error | 1536 |
| B | Q2 | 10 | 1 | error | 1536 |
| B | Q2 | 10 | 2 | error | 1536 |
| B | Q2 | 10 | 3 | error | 1536 |
| B | Q2 | 50 | 1 | error | 1536 |
| B | Q2 | 50 | 2 | error | 1536 |
| B | Q2 | 50 | 3 | error | 1536 |
