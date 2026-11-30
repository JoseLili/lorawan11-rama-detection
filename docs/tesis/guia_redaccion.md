# Tesis: estado de la redacción y guía para continuar

Este archivo sirve para retomar la redacción desde cualquier lugar: otra computadora, otro chat o con el tutor.
Se actualiza al cerrar cada sección. Última actualización: 2026-11-27.

- **Título:** Detección de anomalías en redes de monitoreo atmosférico mediante aprendizaje profundo
- **Dónde vive la tesis:** Overleaf (pdfLaTeX + Biber) es la versión maestra. En el repo hay una copia en
  [`tesis_overleaf/`](../../tesis_overleaf/), que se actualiza al cerrar cada sección. Las fuentes de datos y
  de resultados están en este mismo repo (`JoseLili/lorawan11-rama-detection`).
- **Límite:** 80 páginas, por pedido del tutor.

---

## 1. Reglas fijas (no se discuten de nuevo)

1. **Preámbulo intocable.** El de `Tesis.tex` lo establecieron el PCIC y el tutor. No se cambian paquetes, opciones, estilo de bibliografía (`numeric`), hyperref ni la numeración. La única línea agregada es `\usepackage{colores-tesis}`, debajo de `\usetikzlibrary{positioning, arrows}`.
2. **Estructura de archivos.** `Tesis.tex` (principal) y `capitulos/01_…07_….tex`, que entran con `\include`. Las gráficas van en `figuras/<nombre>.tex`, una por archivo, y entran con `\input`. Completan el proyecto `colores-tesis.sty`, `Referencias.bib` y `UNAM_LOGO2.png`.
3. **Gráficas.** Se hacen en pgfplots y solo con los estilos de `colores-tesis.sty` (`det ensX`, `barra=paraad`, …), nunca con un color suelto. Los dos ejes llevan rótulo y cada número lleva unidad. Un comentario arriba de cada figura dice de qué CSV del repo y de qué filas salen sus números.
4. **Nombres.** En el texto se escriben «NERAD» y «PARAAD-SA», sin macros. Los objetivos no nombran detectores.
5. **En cada revisión se marca** (criterios en la §9):
   - [cursiva]: término en inglés, en `\textit{}` (*bit flipping*, *recall*, *payload*);
   - [abreviatura]: sigla nueva, que se escribe completa la primera vez y se agrega a la lista;
   - [cita]: dónde hace falta una referencia, con su clave o con el aviso de que falta buscarla.
6. **Forma de revisar.** Primero, si la sección está bien. Después, solo los errores reales: en la primera ronda se señalan con su ubicación, la regla y una pista; el cambio exacto se da en la segunda ronda (§2). Lo demás es opcional y se marca así.

## 2. Cómo trabajamos cada sección

Se trabaja **párrafo por párrafo** (acordado el 2026-11-27, a pedido del tesista: escribir él mismo y no recibir el texto resuelto).

1. **Ficha de la sección**, antes de que el tesista escriba. Formato conciso, en tablas (pedido del tesista, 2026-11-30):
   - Una línea de encabezado: la pregunta que contesta la sección, su extensión y la figura o tabla que lleva.
   - **Tabla por párrafo**, con las columnas: **Párrafo** (qué responde) · **Qué escribir** (datos concretos) · **Por qué** (qué gana el lector o qué exige el rigor) · **Apoyo** (fuente en el repo o cita) · **Pista** (cómo abrir, orden, trampa que evitar).
   - **Tabla de marcas**: [abreviatura], [cursiva] y [cita], con qué poner y su apoyo.
   - **Qué no va** en una línea (lo que pertenece a otra sección).
   - **Plan oración por oración** (pedido del tesista, 2026-11-30, desde 4.4): para cada párrafo, una tabla con una fila por oración: **qué dice** (en palabras simples y con el dato exacto) y **cómo empezar** (las primeras palabras, no la oración completa). Los términos técnicos se explican en una línea. El tesista redacta cada oración con sus palabras.
2. **Borrador del tesista**, aunque sea en viñetas.
3. **Revisión, ronda 1:** veredicto (si el párrafo contesta su pregunta) y la lista de **Errores**, cada uno con: lo que escribió (cita literal), qué está mal y por qué (regla), el dato correcto con su fuente en el repo, un **ejemplo análogo** (✗/✓ con otro contenido y la misma estructura, para que se vea la forma sin darle su oración) y qué le toca escribir. **Sin redactar su corrección.** Aparte, **Estilo** (opcional, con la regla explicada).
4. **Ronda 2:** el tesista corrige. Lo que siga mal se da ahora con el cambio exacto.
5. **Texto completo** solo si el tesista lo pide o si hay bloqueo después de dos rondas; el tesista lo reescribe con sus palabras.

La redacción es del tesista (véase «Uso de herramientas de IA» en el README); el asistente revisa, verifica cifras contra el repo y señala cursivas, siglas y citas.

## 3. Plan por fases

**Estructura vigente desde el 2026-11-30** (PDF `TesisJLili-4`, decisión del tesista): 5 capítulos.

| Cap. | Contenido |
|---|---|
| 1. Introducción | Problema, hipótesis, objetivos, metodología, contribución, contenido |
| 2. Sustento teórico | 2.1–2.3 escritas; 2.4–2.9 pendientes |
| 3. Estado del arte | Antes «Trabajos relacionados»; 3.1–3.5 |
| 4. Propuesta | 4.1 Etapa 1 (método: 4.1.1–4.1.4); 4.2 Datos de la RAMA; 4.3 Escenarios de anomalía; 4.4 Protocolo temporal y registro previo; 4.5 Diseño incremental; 4.6 Arquitectura de NERAD; 4.7 Comparador: PARAAD-SA; 4.8 Métricas |
| 5. Resultados | 5.1 Etapa 1 (+ 5.1.1 De la etapa 1 a la etapa 2); 5.2 Elección del diseño (2022); 5.3 Punto de operación; 5.4 Una estación con anomalía; 5.5 Despliegue; 5.6 Anomalía simultánea en estaciones vecinas; 5.7 Sesgo sostenido; 5.8 Resultados negativos; 5.9 TINTO; 5.10 Amenazas a la validez |
| 6. Conclusiones | No aparece en el PDF del 2026-11-30; el tesista confirmó que se agrega como cap. 6 |

| Fase | Qué | Estado |
|---|---|---|
| 0 | Contrato: hipótesis, objetivo general, objetivos específicos y mapa | **Cerrada** (falta que el tutor valide los específicos) |
| 1 | Revisar las secciones 2.1–2.3 ya escritas | **Cerrada**; quedan correcciones pendientes (§7) |
| 2 | Cap. 4, NERAD: 4.2–4.8 | **En curso:** 4.2 y 4.3 con borrador completo y ronda 1 entregada (2026-11-30) |
| 3 | Etapa 1: 4.1 (método) y 5.1 (resultados) | Pendiente |
| 4 | Cap. 5: resultados 5.2–5.10 | Pendiente (la figura 5.1 ya existe) |
| 5 | Resto del cap. 2 y cap. 3 (estado del arte) | Pendiente |
| 6 | Conclusiones, cap. 1 completo, Resumen y Abstract | Pendiente |
| 7 | Revisión global: páginas, términos, números y bibliografía | Pendiente |

Revisiones con el tutor: al cerrar la fase 0, después del cap. 4, después del cap. 5 y al final.

### Presupuesto de páginas

| Capítulo | Págs. | Usadas (2026-11-30) |
|---|---:|---|
| 1. Introducción | 7 | ≈ 5 (versión anterior, por reescribir) |
| 2. Sustento teórico | 14 | ≈ 2.5 |
| 3. Estado del arte | 6 | 0 |
| 4. Propuesta (4.1: 5; 4.2–4.8: 14) | 19 | 4.2 ≈ 2.5 + figura; 4.3 ≈ 3.5 con tabla. Quedan ≈ 7 para 4.4–4.8 |
| 5. Resultados (5.1: 4; 5.2–5.10: 14) | 18 | figura 5.1 |
| 6. Conclusiones | 4 | 0 |
| Referencias y apéndices | 8 | 1 |
| **Total** | **76** | |

## 4. Texto ya acordado (cap. 1)

**Hipótesis** (literal del coloquio, acordada con el tutor):
> Es posible detectar, con un alto grado de confiabilidad, anomalías en la información reportada en redes de sensores utilizando el historial reciente de cada estación y el de sus estaciones vecinas sin incurrir en un exceso de falsos positivos.

**Objetivo general** (literal del coloquio, acordado con el tutor):
> Diseñar un detector de anomalías basado en modelos de aprendizaje profundo que combine la historia temporal de cada estación con la de sus estaciones vecinas, con alta capacidad de detección y una tasa de falsas alarmas acotada, en una red de sensores de ozono.

**Objetivos específicos** (pegados; falta la validación del tutor):
1. Caracterizar el daño y la detectabilidad de los ataques de *bit flipping* en LoRaWAN 1.1 [`loraalliance2017lorawan11`] según la posición del bit modificado, a partir del cambio de banda de calidad del aire definido en la NOM-172-SEMARNAT-2023 [`nom172_semarnat_2024`].
2. Diseñar un detector de anomalías que combine la historia reciente de la estación evaluada con la de sus estaciones vecinas e incorpore un filtro que excluya a las estaciones vecinas sospechosas de estar alteradas.
3. Determinar cuánto aporta a la detección usar a las estaciones vecinas como referencia, frente a usar sólo la historia propia de la estación, con el mismo umbral de falsas alarmas.
4. Evaluar el detector propuesto frente a un detector del estado del arte, mediante el *recall* y los días de falsa alarma al año por estación, en un banco de pruebas y en un periodo de despliegue.
5. Identificar las condiciones en las que el detector propuesto pierde capacidad de detección, como la alteración simultánea de estaciones vecinas o un sesgo sostenido en el tiempo.

**Mapa objetivo → dónde se cumple → dónde se responde** (comentario sobre `\section{Objetivos}`):

| Objetivo | Se cumple en | Se responde en |
|---|---|---|
| Hipótesis | OE3 (con y sin vecinas) y OE4 | Conclusiones, respuesta a la hipótesis |
| OE1 *bit flipping* | 4.1 (método) y 5.1 (resultados) | Conclusiones |
| OE2 Diseño | 4.6 Arquitectura de NERAD | Conclusiones |
| OE3 Aporte de las vecinas | 5.2 Elección del diseño (2022) | Conclusiones |
| OE4 Estado del arte | 5.4 Una estación y 5.5 Despliegue | Conclusiones |
| OE5 Dónde falla | 5.6 Simultánea en vecinas y 5.7 Sesgo sostenido | Conclusiones |

**Términos que se definen después:**
- Falsa alarma = falso positivo en una estación-día (cap. 2). La hipótesis dice «falsos positivos» y el objetivo dice «falsas alarmas»; el texto acordado no se cambia, se aclara con esta definición.
- *Recall* (cap. 2).
- Estación vecina: las 4 más cercanas (definida en 4.2).
- La hipótesis habla de «alto grado de confiabilidad». En 4.8 se dice cómo se mide (*recall* con umbral p99 y días de falsa alarma al año por estación), y se declara que ese criterio se fijó después de ver los resultados.

**Pendiente del resto del cap. 1:** las secciones Definición del problema, Metodología, Contribución y Descripción del contenido son del enfoque anterior y están marcadas con `% REVISAR`. Se reescriben en la fase 6.

## 5. Fase 1 cerrada: cambios aplicados a 2.1–2.3

- 2.1: se borró la oración que usaba LPWAN antes de definirla; se corrigió «Estas características las hacen»; IoT y LPWAN llevan su expansión en inglés y su cita.
  - **Discrepancia (revisión del 2026-11-27):** en `tesis_overleaf/capitulos/02_marco_teorico.tex`, LPWAN no tiene la expansión en inglés ni la cita `raza2017lpwan`. Véase §7.
- 2.1.1: se agregó la definición de «estación» («En una red de monitoreo atmosférico, cada punto de medición se denomina estación y puede alojar uno o varios sensores.»).
- Citas nuevas en el `.bib`, todas verificadas en CrossRef salvo Hyndman, que no tiene DOI:
  - `atzori2010iot` (IoT)
  - `raza2017lpwan` (LPWAN)
  - `akyildiz2002wsn` (redes de sensores)
  - `teh2020sensor` (fallas de medición)
  - `hyndman2021fpp3` (series temporales; OTexts)
  - `chandola2009anomaly` (definición de anomalía)

## 6. Ficha de 4.2 Datos de la RAMA (antes 5.1; ≈ 2 págs.)

**Debe contestar:** ¿de dónde vienen los datos?, ¿qué periodo y qué estaciones?, ¿qué se hizo con los faltantes?, ¿qué es una estación vecina? y ¿cuál es la unidad de análisis?

| Tema | Dato (del repo) | Por qué |
|---|---|---|
| Fuente | Ozono horario (ppb) de la RAMA, publicado por el SIMAT en archivos anuales | Red real con datos públicos |
| Periodo | Matriz horaria del 2020-01-01 al 2026-07-31, con los datos validados del SIMAT (`20RAMA.zip` … `26RAMA.zip`, SHA-256 en `docs/checksums_2020_2026.txt`). NERAD (Ens-Vb-R + filtro) se entrenó solo con 2020–2022; los años 2012–2019 solo entran en variantes y exámenes complementarios (`docs/resultados_rev22_seleccion_2022.md`) | Los periodos de cada etapa van en 4.4 |
| Despliegue | **Corrección del 2026-11-27:** ago–sep 2026 **no** usa datos validados del SIMAT, sino datos **crudos de SINAICA (INECC)**, porque el SIMAT no había publicado el zip. Correspondencia comprobada en jun–jul 2026 contra el zip validado: 29 de 33 estaciones (faltan AJU, INN, MON y MPA), hora desplazada −1 h, correlación 0.9997, 73.9 % de lecturas idénticas, diferencia máxima 7 ppb (`docs/registro_previo_rev22_mas_anios.md`, addendum §8) | Declarar la fuente es parte del rigor; es una amenaza a la validez del despliegue |
| Columnas | 33 estaciones, de ACO a XAL. La «referencia de 2025» es la matriz de 8760 h × 33 estaciones de la etapa 1, armada con las estaciones que reportaron ozono en 2025 (`docs/protocolo_lstm_v4_multianual.md` §3.1; `docs/progreso.md`, J1). Los archivos 2020–2026 tienen 36 columnas de ozono | Ver el motivo de las exclusiones abajo |
| Exclusiones | COY y SJA: el catálogo del SIMAT dice «Finalizó operación en 2017» (`data/reference/cat_estacion_simat.csv`) y no tienen ningún dato en 2020–2026. SFE: deja de reportar en 2023 y no está en la referencia de 2025; incluirla sería otra variante de la matriz (`docs/progreso.md`, verificación del 2026-10-12) | Sin datos en el periodo, o fuera de la referencia |
| Evaluadas | 31 objetivos: 28 principales y 3 de baja representatividad (TLI, INN, AJM), que se reportan aparte | Mínimo por etapa: 2 000 h y 6 meses con dato |
| Solo contexto | HGM (0 h en la etapa de validación, 2022) y XAL (0 h en 2020–2022; canal inactivo, valor 0 y máscara 0) | No hay con qué validarlas |
| Faltantes | `-99`, columnas ausentes y renglones ausentes cuentan como faltantes; rejilla horaria continua (las 2 horas sin renglón de 2024 no se comprimen); no se interpolan; máscara «tiene dato»; solo se alteran horas con dato. Unidad: ppb entero | No inventar mediciones; una ventana de 24 filas = 24 h consecutivas |
| Vecina | Las 4 estaciones más cercanas por distancia haversine, con las coordenadas del catálogo del SIMAT; se fijan una vez y no dependen de los datos. XAL no puede ser vecina; HGM sí (`docs/protocolo_anomalias_red_v1.md`, revisión 8) | Definición del término |
| Unidad | La estación-día, válida si tiene ≥ 12 horas con dato | Pregunta del operador: «¿qué estación reviso hoy?» |

Fuentes en el repo: `docs/protocolo_anomalias_red_v1.md` (§3 y revisión 8) y `docs/protocolo_lstm_v4_multianual.md` (§3.1–3.2).

**Nota sobre la verificación de SFE:** la matriz horaria (`data/processed/o3_2020_2026_ancho.parquet`) no está versionada, así que el año en que SFE deja de reportar se tomó de `docs/progreso.md` y no se volvió a calcular el 2026-11-27. Antes de escribir el año en la tesis, confirmarlo con la matriz o con los archivos anuales del SIMAT.

### Estado de 4.2 y 4.3 (2026-11-30)

Los dos tienen borrador completo del tesista (PDF `TesisJLili-4`). Ronda 1 entregada; los errores están en §7. Verificado contra el repo:
- 36 estaciones en el archivo de 2025 y 33 columnas; 24.3 % y 30.6 % de faltantes en 2025 (`docs/progreso.md`).
- Criterio de 2000 h y 6 meses por etapa; TLI, INN y AJM; HGM y XAL.
- Fórmula de haversine, R = 6371 km, empates por clave (`src/detect/vecinas.py`).
- k = 4 elegido en 21 de 31 estaciones (`docs/protocolo_vecinas_cercanas_v1.md`).
- Distancia a las 4 vecinas, recalculada con el catálogo: mediana 8.70 km y máxima 21.78 km entre las 32 columnas activas; mediana 8.78 km entre las 31 evaluadas.
- p entre 0.10 y 0.30 %, semilla maestra 42, prevalencia de 0.77 % (`docs/protocolo_anomalias_red_v1.md`; `docs/comparador_stc_raad.md`).
- Cambio medio real de 9.3, 17.6 y 32 ppb (revisión 21).
- 240 episodios de sesgo sostenido (99, 90 y 51) y separación de 60 días (`docs/registro_previo_rev23b_ataque_lento.md`).
- Ablación de PARAAD-SA en el artículo original: precisión de 0.84 a 0.70 (`docs/inicio_paraad.md`).

No verificado todavía: ecuación (4.4) contra el código del sesgo sostenido.

### Estado de 4.4 (2026-11-30)

- P1 (división temporal): cerrado en la ronda 2. La figura se cambió por `tablas/protocolo.tex` (`tab:protocolo`), a pedido del tesista.
- P2 (entrenamiento y elección del diseño): texto corregido entregado a pedido del tesista. **Corrección:** los 20 calendarios de entrenamiento tienen cada uno su p sorteada entre 0.10 y 0.30 % (0.137–0.299 %, `results/anomalias_red_v1/resumen_planes.csv`), no p = 0.15 %, como se dijo por error en la ficha.
- P3 (umbral y banco): texto corregido entregado a pedido del tesista. Declara que el banco motivó el filtro de vecinas, pero que τ se eligió con 2022 (remite a 5.10, `sec:validez`).
- **Corrección del 2026-11-30 (error del asistente):** el texto de P1 y el pie de la tabla decían «Ninguna decisión sobre el detector se tomó con datos posteriores a 2023». Es falso. La adopción de Ens-Vb-R se decidió en el examen de despliegue (rev22; el desempate con Vb-M1 no estaba registrado) y la del filtro, con las pruebas T1 y T2 en el banco (rev24) (`docs/bitacora_decisiones.md`). Lo correcto: los pesos, la época, τ y el umbral se fijaron solo con 2020–2023; las adopciones entre versiones congeladas usaron pruebas registradas sobre datos posteriores. La tabla ya está corregida; P1 y P3 llevan cambios exactos.
- P4 se divide en dos: P4a, despliegue (decisivo para Ens-Vb-R; descriptivo para NERAD), y P4b, años adicionales. Pregunta abierta: la adopción del 2026-11-07 se decidió con datos de SINAICA. Hay que saber si el recálculo con el zip de noviembre la confirma.
- P5: pendiente.

## 7. Pendientes abiertos

**Tesista**

1. Ronda 2 de 4.2 y 4.3 (errores de la ronda 1 del 2026-11-30):
   - **Despliegue:** el tesista confirmó (2026-11-30) que usó un `26RAMA.zip` nuevo, publicado en noviembre de 2026. **Falta subir al repo** el SHA-256 del zip (`docs/checksums_*`), el fin de la ventana y los resultados recalculados; hasta entonces, `docs/resultados_rev22_examen_despliegue_2026.md`, `docs/resultados_rev24_exclusion_vecinas.md`, el README y `presentacion/figuras/protocolo.tex` siguen diciendo SINAICA, y las cifras de 5.5 no se pueden verificar. Además, hay texto pegado: «2026utilizóe usó».
   - «*parts per bicomoion*» → *parts per billion*.
   - La cita [5] (`akyildiz2002wsn`) aparece en la ablación de PARAAD-SA (4.2) y en la forma de sesgo de PARAAD-SA (4.3). La fuente correcta es Allka et al. (2024), `allka2024paraad` en `docs/referencias.bib`, que falta en el `.bib` de la tesis. También hay que distinguir el PARAAD-SA del artículo de la reimplementación en la RAMA, y PARAAD-SA se usa antes de definirse (4.7).
   - «validació4022» → «validación de 2022».
   - Plural: «estación-días» → «estaciones-día» (4.2, 4.3 y el pie de la figura 5.1). «horas-estación» ya está bien.
   - Falta decir que el criterio de elegibilidad se fijó antes de entrenar.
   - La mediana de 8.7 km corresponde a las 32 columnas activas; decir sobre qué conjunto se calcula.
   - «se reporta cuántas fueron»: falta decir dónde (`\ref`) o el número.
   - «no se usaron correlaciones en datos de 2023 a 2026»: es ambiguo, porque sugiere que sí se usaron con otros años.
   - «canal inactivo» se usa sin definir.
   - *haversine* en cursiva, o «fórmula del semiverseno».
2. **Decidido el 2026-11-30: siglas en redonda en toda la tesis** (§9.2). Falta aplicarlo en el cap. 1 (*IoT*, *LPWAN*, *LoRa*, *LoRaWAN*, *ML* en cursiva) y en 2.1 (*LPWAN*).
3. Correcciones de la fase 1 (revisión del 2026-11-27, `capitulos/02_marco_teorico.tex`):
   - Quitar el espacio antes de `~\cite` en 4 lugares («sensores ~\cite», «medición ~\cite», «entorno ~\cite», «causa ~\cite»): el espacio y la tilde juntos dejan un hueco doble.
   - LPWAN: falta la expansión en inglés (*Low-Power Wide-Area Network*) y la cita `raza2017lpwan`, que ya está en el `.bib` pero no se cita.
   - `akyildiz2002wsn` está al final de la definición de «estación», que el artículo no contiene (es una revisión de redes de sensores inalámbricas). La cita va en la primera oración de 2.1.1; la definición de «estación» es una convención de esta tesis y no lleva cita.
   - 2.2, último párrafo: la relación entre las mediciones de estaciones cercanas es la base de la hipótesis y no tiene cita. [cita: falta buscarla, p. ej. la primera ley de Tobler o un trabajo de control de calidad espacial como `lussana2010sct`, ya en `docs/referencias.bib`; se cita solo si se lee].
4. Figura `figuras/recall_banco_p99.tex` y su pie: *Recall* en cursiva, en el rótulo del eje y en el pie; «1\,777 estación-días» → «1\,777 estaciones-día» (en los compuestos de dos sustantivos solo se pluraliza el primero, como en «horas-hombre»). Las cifras sí coinciden con `results/linea_base/rev24/metricas_banco.csv` (verificado el 2026-11-27; tp + fn = 1 777).

- **Conclusiones:** agregar `capitulos/06_conclusiones.tex` (confirmado el 2026-11-30).
- Maquetación (cuando 5.4 tenga texto): la figura 5.1 sale antes del título del cap. 5, queda una página en blanco (26) y el título de 5.4 choca con el pie de página.

- **`Referencias.bib`** (revisado el 2026-11-30):
  - agregar `allka2024paraad` (DOI verificado en CrossRef el 2026-11-07, `docs/crossref_verificados_2026-11-07.csv`);
  - `loraalliance2017lorawan11`: la URL no se imprime porque `howpublished` no existe en `@techreport`, y «Accessed: 2025» sale en inglés. Pasar a `url` + `urldate`;
  - `nom172_semarnat_2024`: la URL sale dos veces (`note` y `url`) y apunta a la portada del DOF, no al documento;
  - `simat_rama_bd`: fecha de consulta pendiente, con `urldate`;
  - quitar `manualCNC` y `jha2021temperature`, que no tienen relación con la tesis ni aparecen en el repo;
  - Alizadeh y Bidgoly (2023): en `docs/referencias_literatura.md` figura como «texto por leer», pero el cap. 1 describe su contenido. Confirmar que se leyó (regla 5).

- **Compilación (avisos del 2026-11-30, arreglos probados aquí):** quitar el `\begin{figure}` alrededor de la tabla del protocolo; `\chapter{Sustento teórico}` sin `\parbox` (quita el desborde del índice y los avisos de hyperref); `\noindent` antes de la tabla de abreviaturas; borrar el `simat_rama_bd` repetido; `month = {10}` en LoRaWAN; quitar `year` y `month` de la NOM-172. Los avisos de `inputenc` y `csquotes` vienen del preámbulo intocable y no afectan el PDF.

**Tutor**

5. Validar los 5 objetivos específicos y confirmar si las 80 páginas incluyen portada, índices y bibliografía.

**Para fases posteriores (no urgentes)**

6. Abreviaturas por agregar: NOM (Norma Oficial Mexicana, ya está), LPWAN, RAMA, SIMAT, ppb, LSTM.
7. Lista de abreviaturas de `Tesis.tex`: *Plaintext* y *Ciphertext* no son abreviaturas (se quitan); las expansiones en inglés van en cursiva; orden alfabético; «AES CTR» → «AES-CTR». Fase 7.
8. Cita por armar: datos de la RAMA/SIMAT (entrada del `.bib`).
9. Al llegar a cada capítulo, pasar al `Referencias.bib` de la tesis las entradas que ya están en `docs/referencias.bib` (PARAAD, STC-RAAD, SCT, TITAN, GDN, Saito, Chicco, etc.), solo las que se hayan leído.
10. Portada y metadatos: la fecha dice «Junio, 2025», y `pdftitle`/`pdfauthor` tienen el texto de la plantilla. Como el preámbulo es intocable, preguntar al tutor antes de cambiar `\hypersetup`; la fecha de la portada está en el cuerpo y se actualiza al final.
11. Mapa `figuras/mapa_estaciones.tex`: las coordenadas (longitud, latitud, altitud) están en `data/reference/cat_estacion_simat.csv` (69 estaciones; el archivo está en Latin-1, no en UTF-8).

## 8. Reglas de redacción (resumen)

1. Un párrafo, una idea. La primera oración dice la idea.
2. Oraciones de 35 palabras como máximo.
3. Precisión sobre adorno: un número con su unidad, no «buen desempeño».
4. Cada número sale de un CSV del repo.
5. Cada afirmación ajena lleva cita, y se cita solo lo que se leyó.
6. Un término, un nombre: estación-día, falsa alarma, estación vecina, NERAD, PARAAD-SA.
7. Siglas completas la primera vez, y en la lista de abreviaturas.
8. Método y resultados en pasado; lo que sigue siendo cierto, en presente.
9. Toda figura o tabla se cita en el texto antes de aparecer, y el texto dice qué hay que ver en ella.
10. Cada objetivo del cap. 1 tiene su respuesta en las Conclusiones.

### Orden de escritura

Fase 0 → 2.1–2.3 → 4.2–4.8 → 4.1 y 5.1 → 5.2–5.10 → resto del cap. 2 → cap. 3 → Conclusiones → cap. 1 completo → Resumen.

## 9. Cursivas, siglas y citas: cuándo

Criterio: *Ortografía de la lengua española* (RAE y ASALE, 2010), §§ sobre extranjerismos y abreviaciones.

### 9.1 Cursiva (`\textit{}`)

| Va en cursiva | Ejemplos de la tesis |
|---|---|
| Palabra extranjera no adaptada al español, **cada vez** que aparece, no solo la primera | *bit flipping*, *recall*, *payload*, *gateway*, *end device*, *dataset* (mejor: «conjunto de datos») |
| La expansión en inglés de una sigla | (LPWAN, por sus siglas en inglés, *Low-Power Wide-Area Network*) |
| Latinismos no adaptados | *a priori*, *et al.* |
| Un término la primera vez que se define (opcional, pero igual en toda la tesis) | Se denomina *estación-día* a… |

| **No** va en cursiva | Ejemplos |
|---|---|
| Siglas, aunque vengan del inglés | IoT, LPWAN, MIC, AES, XOR, LSTM, RAMA, SIMAT |
| Nombres propios: protocolos, productos, programas, organismos, detectores | LoRa, LoRaWAN, CayenneLPP, Python, NERAD, PARAAD-SA |
| Palabras ya incluidas en el diccionario sin marca de extranjerismo | bit, byte, píxel |
| Símbolos y unidades | ppb, h, %, O₃ |

- Si existe un equivalente en español de uso común, se prefiere: «umbral» (no *threshold*), «conjunto de datos», «aprendizaje automático» (no *machine learning*), «ensamble».
- Los nombres de campos de la especificación (FRMPayload, FCnt, DevAddr) se escriben siempre igual; se propone `\texttt{}`. Nunca se anidan cursivas: `\textit{FRM\textit{payload}}` es un error que dejó un reemplazo automático en el cap. 1.

### 9.2 Siglas

1. La primera vez en el cuerpo: forma completa en español y, entre paréntesis, la sigla; si la sigla es del inglés, también la expansión en inglés en cursiva. Ejemplo: «redes de área amplia y bajo consumo (LPWAN, por sus siglas en inglés, *Low-Power Wide-Area Network*)».
2. Después, solo la sigla. No se vuelve a expandir, salvo en el Resumen y el Abstract, que se leen por separado.
3. No se usa una sigla antes de definirla (incluidos títulos de sección y pies de figura que aparezcan antes).
4. El plural de las siglas es invariable: «las LSTM», «los MIC»; nunca «LSTMs».
5. Cada sigla nueva se agrega a la lista de abreviaturas en el mismo momento.
6. Si una sigla aparece una o dos veces en toda la tesis, mejor no crearla y escribir el término completo.

### 9.3 Cuándo poner una cita

| Lleva cita | Ejemplo en la tesis |
|---|---|
| Definición tomada de la literatura | anomalía `chandola2009anomaly`; LSTM (Hochreiter y Schmidhuber, 1997, por agregar) |
| Dato, fecha o cifra ajena | «En 2009 se empezó a desarrollar LoRa» (cap. 1, sin cita) |
| Norma, especificación o fuente de datos | NOM-172, LoRaWAN 1.1, datos de la RAMA/SIMAT |
| Método, algoritmo o herramienta que se usa y no es propio | ensamble, bootstrap por bloques, PARAAD, TINTO |
| Afirmación sobre lo que hicieron o señalaron otros | «trabajos previos han señalado…» (cap. 1, sin cita) |
| Afirmación empírica no obvia sobre el fenómeno | ciclo diario y estacionalidad del ozono |

| **No** lleva cita | Qué se hace en su lugar |
|---|---|
| Resultados propios | Remitir a la figura, tabla o sección (`\ref`) |
| Decisiones propias de diseño | Justificarlas con un argumento o un resultado propio |
| Definiciones propias de la tesis | estación-día, estación vecina, daño |
| Conocimiento común para un lector de maestría | qué es un bit o una operación XOR |

Forma:
- La cita va junto a la afirmación que respalda, antes del punto: `… sensores~\cite{akyildiz2002wsn}.` Sin espacio antes de la tilde.
- Si respalda solo una parte del párrafo, va en esa oración, no al final del párrafo.
- Varias fuentes: `\cite{a,b}`.
- Se cita solo lo que se leyó. Si algo se conoce por una fuente secundaria, se cita la secundaria o se lee la original.
- En los borradores, una cita que falta se marca así: `[cita: falta buscarla]` o `[cita: clave]`.
