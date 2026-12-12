# Apéndice A. Reproducibilidad {#sec:ap_reproducibilidad}

En este apéndice describo cómo reproducir el análisis: dónde está el código, de dónde provienen los datos, en qué entorno se ejecutó, en qué orden se corren los notebooks y qué reglas siguen.

**Repositorio.** Todo el código, la documentación metodológica y las bitácoras de revisión están en un repositorio público de GitHub, con licencia MIT. La versión que corresponde a esta tesina es la etiqueta `tesis-v1`. El repositorio se organiza en seis carpetas:

- `notebooks/`: los notebooks del análisis (Apéndice B);
- `outputs/`: las tablas que exporta cada notebook de modelado, con un manifiesto de ejecución;
- `reports/`: las bitácoras de revisión, los reportes metodológicos y las figuras;
- `docs/`: el planteamiento, los metadatos de la ENIGH y tablas auxiliares;
- `tesis/`: los borradores en Markdown y el proyecto LaTeX de este documento;
- `data/`: los datos locales, que no se versionan por su tamaño.

La carpeta `src/` conserva código de ejecuciones anteriores; los notebooks activos no dependen de él.

**Datos.** Los microdatos de la ENIGH son públicos y se descargan del sitio del INEGI [@inegi_enigh2018; @inegi_enigh2020; @inegi_enigh2022; @inegi_enigh2024]. Los archivos originales se colocan sin modificar en `data/raw/EINGH/<año>/`. Las tablas intermedias y las bases de modelado se regeneran con los notebooks.

**Entorno.** Los notebooks se ejecutaron con Python 3.11.3, pandas 3.0.6, NumPy 2.4.6, statsmodels 0.15.0, SciPy 1.17.1 y scikit-learn 1.9.1. La sección 2.9 describe el equipo y los tiempos de ejecución.

**Orden de ejecución.** El Cuadro A.1 muestra la secuencia que reproduce los resultados de la tesina. Cada paso lee lo que exporta el anterior.

| Paso | Notebooks | Qué produce | Dónde lo guarda |
| ---: | --- | --- | --- |
| 1 | 02 y 03 | Tablas de los cuatro años con tipos corregidos, geografía y categorías decodificadas | `data/interim/revision_3/` |
| 2 | 04 y 05 | Validación de llaves y cardinalidades; bases de personas y de hogares | `data/interim/revision_4/` |
| 3 | 09 | Índice de Gini y brechas descriptivas | `reports/figures_documentacion/` |
| 4 | 12, una vez por año | Base de determinantes de cada levantamiento | `data/processed/determinantes_<año>/` |
| 5 | 13 | Diagnóstico de regresión con 2024 | `reports/tables/regresion_diagnostico/` |
| 6 | 14 | Modelo común y comparación temporal | `outputs/comparacion_temporal_determinantes/` |
| 7 | 15 | Escalera de especificaciones, supuestos y bases de modelado | `outputs/especificacion_validacion_fuera_muestra/` |
| 8 | 16 | Modelo final, efectos promedio y robustez | `outputs/interpretacion_modelo_final/` |
| 9 | 17 | Figuras y cuadros de la tesina | `tesis/latex/figuras/` |

: Orden de ejecución de los notebooks que reproducen los resultados. Fuente: elaboración propia. {#tbl:ejecucion}

**Reglas de los notebooks.** Todos los notebooks siguen las mismas reglas, fijadas en el archivo `AGENTS.md` del repositorio:

- **Unidad declarada:** cada notebook declara al inicio su unidad de análisis.
- **Código visible:** todo el código sustantivo está en el propio notebook, sin módulos propios que oculten la preparación, el modelado o la exportación.
- **Granularidad:** las tablas de distinta granularidad no se combinan sin validar la cardinalidad de la unión.
- **Validaciones que detienen:** la ejecución se detiene si aparece un código no catalogado, una llave duplicada o una base incompleta.
- **Exportación al final:** los resultados visibles provienen de la ejecución en curso, y la exportación es el último paso.
- **Manifiestos:** los notebooks de modelado registran la fecha de ejecución, las versiones de las bibliotecas y el estado de revisión.
- **Submuestra de prueba:** los notebooks 15 y 16 pueden ejecutarse con una fracción de los hogares para depurar el código. En ese modo la exportación queda bloqueada.
- **Cortes transversales:** las selecciones exploratorias hechas con un año no se trasladan automáticamente a otro.

**Reproducibilidad comprobada.** El notebook 14 se ejecutó dos veces de principio a fin, y sus resultados fueron idénticos byte por byte (sección 2.4). Al cierre del trabajo, la cadena completa del notebook 05 al 16 se ejecutará de nuevo con tiempos registrados, como prueba final.

# Apéndice B. Los notebooks y su lugar en la tesina {#sec:ap_notebooks}

El Cuadro B.1 resume qué hace cada notebook, su estado y en qué secciones de la tesina se usa. Los notebooks descriptivos y los descartados se conservan con su documentación, porque forman parte del recorrido que describo en los capítulos 1 y 2.

| Notebook | Qué hace | Estado | Secciones |
| --- | --- | --- | --- |
| 00 | Resumen de avances de las primeras revisiones | Auxiliar | — |
| 01 | Inventario y exploración de las variables de los cuatro años (revisión 1) | Antecedente | 1.3 |
| 02 | Corrección de tipos de datos y unión del catálogo geográfico (revisión 2) | Activo | 1.3 y 1.4.6 |
| 03 | Decodificación de las variables categóricas (revisión 3) | Activo | 1.3 y 1.4.2 |
| 04 | Llaves y cardinalidades entre tablas (revisión 4) | Activo | 1.2 y 1.4.1 |
| 05 | Bases de personas y de hogares | Activo | 1.3 y 1.4 |
| 06 | Tablero exploratorio | Descriptivo | 1.7 |
| 07 | Análisis regional de ingresos | Descriptivo | 1.7 |
| 08 | Calidad de las bases analíticas | Descriptivo | 1.4.3 y 1.6.4 |
| 09 | Desigualdad territorial e índice de Gini | Descriptivo | 1.6.4 y 1.7 |
| 10 | Deflactor común a pesos de 2024 | Descartado | 1.4.4 |
| 11 | Diseño muestral con réplicas *jackknife* | Descartado | 1.4.5 |
| 12 | Base de determinantes de cada año | Activo | 1.5 |
| 13 | Primer modelo de diagnóstico con 2024 | Activo | 2.3 |
| 14 | Modelo común y comparación temporal | Activo | 2.4 |
| 15 | Escalera de especificaciones, supuestos y estimadores alternativos | Activo | 1.6 y 2.5 a 2.7 |
| 16 | Modelo final, efectos promedio y robustez | Activo | 2.8 y capítulo 3 |
| 17 | Figuras y cuadros de la tesina | Activo | Todo el documento |
| `estabilidad_de_bases` | Variables comparables entre años y faltantes | Auxiliar | 1.3 |

: Notebooks del repositorio, su estado y las secciones de la tesina que los usan. Activo: forma parte de la cadena que reproduce los resultados. Fuente: elaboración propia. {#tbl:notebooks}

# Apéndice C. Homologación de variables entre levantamientos {#sec:ap_homologacion}

Las variables categóricas se homologan **por código**, no por etiqueta, porque varias etiquetas de 2024 vienen alteradas en los archivos fuente (sección 1.4.2). Cada código se cruza con su etiqueta esperada, y la ejecución se detiene si un código no tiene la etiqueta esperada o no está en el catálogo. Este apéndice documenta las reglas.

**Escolaridad.** El Cuadro C.1 muestra el cambio de 2024 en el catálogo del nivel educativo y la categoría homologada de cada código.

| Código | Etiqueta 2018–2022 | Categoría | Etiqueta 2024 | Categoría |
| ---: | --- | --- | --- | --- |
| 00 | Ninguno | Sin escolaridad o inicial | Ninguno | Sin escolaridad o inicial |
| 01 | Preescolar | Sin escolaridad o inicial | Preescolar o kínder | Sin escolaridad o inicial |
| 02 | Primaria | Primaria | Primaria | Primaria |
| 03 | Secundaria | Secundaria | Secundaria | Secundaria |
| 04 | Preparatoria o bachillerato | Media superior | Preparatoria o bachillerato | Media superior |
| 05 | Normal | Normal | Normal | Normal |
| 06 | Carrera técnica o comercial | Técnica o comercial | Estudios técnicos o comerciales | Técnica o comercial |
| 07 | Profesional | Licenciatura o profesional | Licenciatura o Ingeniería (profesional) | Licenciatura o profesional |
| 08 | Maestría | Posgrado | Especialidad | Posgrado |
| 09 | Doctorado | Posgrado | Maestría | Posgrado |
| 10 | – | – | Doctorado | Posgrado |

: Homologación del nivel educativo aprobado (`nivelaprob`) por código. En 2024 el código 08 pasó a Especialidad, y Maestría y Doctorado se recorrieron a 09 y 10. Especialidad, Maestría y Doctorado se agrupan en Posgrado, siguiendo la clasificación de la SEP. Fuente: elaboración propia con la documentación de la ENIGH 2018–2024 (INEGI); notebooks 14 y 15. {#tbl:homol_escolaridad}

**Demás variables.** El Cuadro C.2 resume cómo se construyó cada variable categórica del modelo final a partir de la ENIGH.

| Variable | Fuente | Construcción | Referencia |
| --- | --- | --- | --- |
| Parentesco | `parentesco` (primer dígito) | 1 jefe(a); 2 cónyuge o pareja; 3 hijo(a); 4 y 5 sin parentesco o trabajo doméstico; 6 otro pariente | Jefe(a) |
| Estado conyugal | `edo_conyug` | 2018–2022: 1 unión libre; 2 casado; 3 y 4 separado o divorciado; 5 viudo; 6 soltero. 2024: 1 unión libre; 2 a 4 casado (civil, religioso o ambos); 5 y 6 separado o divorciado; 7 viudo; 8 soltero | Soltero(a) |
| Autoadscripción indígena | `etnia` | 1 sí; 2 no | No |
| Alfabetismo | `alfabetism` | Sí; no | Sí |
| Tamaño de la empresa | `tam_emp` del trabajo principal | 1 persona; 2 a 5; 6 a 10; 11 a 50; 51 a 250; 251 o más; no sabe; no aplica | 2 a 5 personas |
| Estrato socioeconómico | `est_socio` | 1 bajo; 2 medio bajo; 3 medio alto; 4 alto | Bajo |
| División ocupacional | `sinco` del trabajo principal | Primer dígito: las nueve divisiones coinciden en el SINCO 2011 (2018) y el SINCO 2019 (2020 a 2024); el código 0980 es trabajo en el extranjero | Actividades elementales y de apoyo |
| Sector de actividad | `scian` del trabajo principal | Dos primeros dígitos, agrupados en once grupos (Cuadro C.4) | Comercio |
| Tamaño de localidad | `tam_loc` | Menos de 2,500; 2,500 a 14,999; 15,000 a 99,999; 100,000 habitantes o más | 100,000 o más |
| Composición del hogar | `tot_integ`, `menores`, `p65mas` | Integrantes, menores de edad y personas de 65 años o más del hogar; se valida que sean constantes dentro del hogar | Numéricas |

: Construcción de las variables categóricas y del hogar a partir de la ENIGH. Las variables del trabajo principal tienen la categoría *No aplica* para quien no lo reporta. Fuente: elaboración propia con la documentación de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:homol_variables}

**Años y grados de escolaridad.** La ENIGH registra el nivel y los grados aprobados, pero no el antecedente escolar. Para los años de escolaridad y el grado relativo al nivel adopté la convención del Cuadro C.3. Los años son $S_i = b + \min(g_i, \bar g)$, y el grado relativo es $\min(g_i, \bar g) - g^c$, donde $g_i$ son los grados aprobados.

| Nivel | $b$ | $\bar g$ | $g^c$ | Nota |
| --- | ---: | ---: | ---: | --- |
| Ninguno y preescolar | 0 | 0 | 0 | El preescolar no cuenta como escolaridad básica |
| Primaria | 0 | 6 | 6 | |
| Secundaria | 6 | 3 | 3 | |
| Preparatoria o bachillerato | 9 | 3 | 3 | |
| Normal | 12 | 5 | 4 | Supone normal de licenciatura; sobreestima en cohortes con normal básica |
| Técnica o comercial | 9 | 4 | 3 | Supone antecedente de secundaria |
| Licenciatura | 12 | 6 | 4 | |
| Especialidad (solo 2024) | 16 | 3 | 1 | |
| Maestría | 16 | 3 | 2 | |
| Doctorado | 18 | 6 | 3 | |

: Convención para los años y el grado relativo de escolaridad: años previos al nivel ($b$), tope de grados del nivel ($\bar g$) y grado típico de conclusión ($g^c$). Fuente: elaboración propia; notebook 15. {#tbl:homol_anios}

**Sectores de actividad.** El Cuadro C.4 muestra cómo se agruparon los sectores del SCIAN para que fueran comparables entre sus versiones de 2013 y 2018.

| Grupo de sectores | Sectores SCIAN (dos dígitos) |
| --- | --- |
| Agropecuario | 11 |
| Minería y energía | 21 y 22 |
| Construcción | 23 |
| Manufacturas | 31 a 33 |
| Comercio | 43 y 46 |
| Transporte | 48 y 49 |
| Servicios profesionales, financieros e información | 51 a 56 |
| Educación y salud | 61 y 62 |
| Alojamiento, alimentos y esparcimiento | 71 y 72 |
| Otros servicios | 81 |
| Gobierno | 93 |
| Especial o no especificado | Códigos especiales (09, 10, 97 y 99) |

: Agrupación de los sectores del SCIAN en once grupos estables entre las versiones 2013 y 2018, más una categoría residual. Fuente: elaboración propia con base en INEGI (2013, 2018); notebook 15. {#tbl:homol_scian}

**Frecuencias.** Los Cuadros C.5 y C.6 muestran cuántas personas hay en cada categoría homologada en cada año. Sirven para valorar la precisión de los efectos de las categorías pequeñas, como la Normal o el trabajo en el extranjero.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| *Nivel educativo* | | | | |
| Sin escolaridad o inicial | 4,934 | 4,942 | 4,452 | 4,188 |
| Primaria | 29,209 | 31,748 | 29,555 | 28,255 |
| Secundaria | 36,552 | 41,757 | 42,029 | 42,046 |
| Media superior | 23,626 | 28,896 | 31,104 | 32,230 |
| Técnica o comercial | 3,953 | 4,552 | 4,249 | 3,513 |
| Normal | 584 | 663 | 651 | 422 |
| Licenciatura o profesional | 19,276 | 24,322 | 26,862 | 27,905 |
| Posgrado | 1,920 | 2,514 | 2,612 | 3,020 |
| *Parentesco con la jefatura* | | | | |
| Jefe(a) | 58,573 | 66,579 | 67,746 | 68,035 |
| Cónyuge o pareja | 23,998 | 27,221 | 27,727 | 27,978 |
| Hijo(a) | 28,073 | 34,510 | 34,702 | 34,506 |
| Otro pariente | 8,807 | 10,399 | 10,672 | 10,391 |
| Sin parentesco o trabajo doméstico | 603 | 685 | 667 | 669 |
| *Estado conyugal* | | | | |
| Soltero(a) | 27,807 | 33,487 | 35,028 | 35,207 |
| Casado(a) | 50,906 | 55,898 | 55,015 | 53,179 |
| Unión libre | 25,670 | 30,850 | 31,263 | 32,346 |
| Separado(a) o divorciado(a) | 11,689 | 14,488 | 15,137 | 15,717 |
| Viudo(a) | 3,982 | 4,671 | 5,071 | 5,130 |
| *Autoadscripción indígena* | | | | |
| No | 81,607 | 94,231 | 100,276 | 104,264 |
| Sí | 38,447 | 45,163 | 41,238 | 37,315 |
| *Estrato socioeconómico* | | | | |
| Bajo | 28,016 | 32,718 | 32,636 | 29,629 |
| Medio bajo | 64,402 | 74,873 | 76,000 | 72,311 |
| Medio alto | 20,082 | 23,314 | 24,004 | 27,766 |
| Alto | 7,554 | 8,489 | 8,874 | 11,873 |
| *Tamaño de localidad* | | | | |
| 100,000 habitantes o más | 43,910 | 50,343 | 52,041 | 54,544 |
| 15,000 a 99,999 habitantes | 15,745 | 17,974 | 18,542 | 16,662 |
| 2,500 a 14,999 habitantes | 16,363 | 19,207 | 18,671 | 17,301 |
| Menos de 2,500 habitantes | 44,036 | 51,870 | 52,260 | 53,072 |
| *Inserción laboral* | | | | |
| Subordinado | 88,185 | 99,278 | 104,419 | 104,929 |
| Independiente | 26,726 | 33,332 | 32,186 | 31,445 |
| Sin trabajo principal | 5,143 | 6,784 | 4,909 | 5,205 |

: Frecuencia de las categorías homologadas de la persona, el hogar y el territorio. Personas de la muestra de cada año antes de la regla de plausibilidad (en 2024 incluye el registro excluido). Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:frec_persona}

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| *Tamaño de la empresa* | | | | |
| 1 persona | 23,261 | 26,200 | 26,575 | 26,026 |
| 2 a 5 personas | 36,500 | 45,247 | 44,539 | 44,142 |
| 6 a 10 personas | 12,449 | 14,403 | 15,350 | 15,111 |
| 11 a 50 personas | 20,037 | 22,108 | 23,443 | 24,185 |
| 51 a 250 personas | 10,149 | 11,287 | 11,579 | 12,027 |
| 251 personas o más | 9,959 | 10,627 | 12,159 | 11,784 |
| No sabe | 2,556 | 2,738 | 2,960 | 3,099 |
| Sin trabajo principal | 5,143 | 6,784 | 4,909 | 5,205 |
| *División ocupacional (SINCO)* | | | | |
| 1 Funcionarios, directores y jefes | 4,049 | 4,583 | 5,073 | 5,153 |
| 2 Profesionistas y técnicos | 15,085 | 17,811 | 19,852 | 20,149 |
| 3 Auxiliares administrativos | 6,244 | 7,224 | 7,428 | 7,467 |
| 4 Comerciantes y ventas | 13,380 | 16,091 | 16,679 | 16,414 |
| 5 Servicios personales y vigilancia | 9,848 | 10,267 | 11,614 | 11,493 |
| 6 Agropecuarios | 11,341 | 13,439 | 12,721 | 12,691 |
| 7 Artesanales y construcción | 12,135 | 13,742 | 13,956 | 13,031 |
| 8 Operadores y conductores | 12,184 | 14,035 | 14,482 | 14,867 |
| 9 Actividades elementales y de apoyo | 30,245 | 35,020 | 34,333 | 34,601 |
| Trabajo en el extranjero | 400 | 398 | 467 | 508 |
| Sin trabajo principal | 5,143 | 6,784 | 4,909 | 5,205 |
| *Sector de actividad (SCIAN)* | | | | |
| Agropecuario | 19,440 | 23,031 | 20,991 | 21,969 |
| Minería y energía | 1,153 | 1,355 | 1,416 | 1,524 |
| Construcción | 10,399 | 11,870 | 12,244 | 11,818 |
| Manufacturas | 18,904 | 21,781 | 21,998 | 21,805 |
| Comercio | 18,927 | 22,565 | 23,502 | 23,210 |
| Transporte | 4,498 | 5,089 | 5,237 | 5,602 |
| Servicios profesionales, financieros e información | 7,352 | 9,022 | 9,921 | 9,249 |
| Educación y salud | 8,420 | 9,307 | 9,779 | 10,285 |
| Alojamiento, alimentos y esparcimiento | 10,021 | 10,481 | 12,135 | 12,314 |
| Otros servicios | 10,842 | 12,366 | 12,956 | 12,899 |
| Gobierno | 4,329 | 5,306 | 5,215 | 4,796 |
| Especial o no especificado | 626 | 437 | 1,211 | 903 |
| Sin trabajo principal | 5,143 | 6,784 | 4,909 | 5,205 |

: Frecuencia de las categorías homologadas del trabajo principal. Personas de la muestra de cada año antes de la regla de plausibilidad (en 2024 incluye el registro excluido). Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:frec_trabajo}

# Apéndice D. Registro de decisiones {#sec:ap_decisiones}

Los Cuadros D.1 y D.2 reúnen las decisiones metodológicas principales, la alternativa que descarté y la razón. Las secciones indicadas desarrollan cada una.

| Decisión | Alternativa descartada | Razón | Sección |
| --- | --- | --- | --- |
| Persona de 18 años o más con ingreso laboral positivo como unidad | El hogar | La pregunta es sobre personas; la participación queda como limitación | 1.3 y 1.5 |
| Agregar trabajos e ingresos a una fila por persona antes de unir | Unir las tablas directamente | Las uniones de uno a muchos duplican personas | 1.4.1 |
| Homologar categorías por código | Homologar por etiqueta | Etiquetas alteradas y códigos que cambian de significado en 2024 | 1.4.2 |
| *No aplica* para faltantes estructurales | Imputar o descartar | Quien no tiene trabajo principal no tiene contrato: no es un faltante | 1.4.3 |
| Ingreso nominal en el modelo | Deflactar con un factor común | Las diferencias de logaritmos no dependen de los precios; el factor no se validó para el ingreso individual | 1.4.4 |
| Errores agrupados por hogar; ponderadores como sensibilidad | Diseño completo con réplicas *jackknife* | Las réplicas no son las oficiales y su validación quedó pendiente | 1.4.5 y 3.10.4 |
| Región, tamaño de localidad y entidad | Municipio | De 34 a 40 hogares por municipio en la mediana | 1.4.6 |
| Regla de plausibilidad de una cola ($z > 8$) | Recortar las colas | Truncar según la variable dependiente sesga los coeficientes | 1.6 |

: Decisiones sobre los datos. Fuente: elaboración propia; capítulo 1. {#tbl:decisiones_datos}

| Decisión | Alternativa descartada | Razón | Sección |
| --- | --- | --- | --- |
| Logaritmo de $1+$ingreso | Pesos; transformación de Box–Cox óptima por año | $R^2$ de 0.067 en pesos y 0.457 en logaritmo; lectura porcentual comparable entre años | 2.3 y 2.6.2 |
| Un modelo por año | Un modelo combinado | Los coeficientes cambian entre años ($\chi^2_{69} = 1{,}566.8$) | 2.4 |
| Edad cuadrática y *spline* de horas | Formas lineales | Los suavizados muestran perfiles curvos; es la mayor ganancia fuera de muestra | 2.5.2 |
| Edad en lugar de experiencia potencial | Experiencia potencial | Ajuste igual; la edad no depende de años de escolaridad aproximados | 2.5.2 |
| Grado relativo al nivel | Años totales junto con los niveles | GVIF de 21 y una prima negativa para la licenciatura | 2.5.3 |
| Escolaridad leída en M3 | Escolaridad leída en M5 | La ocupación es en parte resultado de la escolaridad (mal control) | 2.5.4 |
| Interacciones que reducen el BIC y mejoran la validación cruzada en los cuatro años | Interacciones significativas | Con una muestra grande, casi toda interacción es significativa | 2.5.5 |
| Contraste conjunto de inserción laboral | Cambiar solo la subordinación | Crearía combinaciones imposibles, como un independiente con contrato | 2.8 |
| Efectos promedio contrafactuales | Leer los coeficientes | Con interacciones, un coeficiente describe solo a la categoría de referencia | 2.8 |
| Corrección de Holm por familia de contrastes | Valores $p$ sin corregir | Con decenas de contrastes, algunos serían significativos por azar | 2.8 |
| Contracción bayesiana empírica de los efectos estatales | Modelo mixto con intercepto por entidad | El modelo mixto no convergió de forma confiable | 2.7 |
| Brecha de género por región y por localidad | Brecha por cada combinación | Las 16 combinaciones salen de 7 parámetros | 3.5 |

: Decisiones sobre los modelos y su interpretación. Fuente: elaboración propia; capítulos 2 y 3. {#tbl:decisiones_modelos}

<!--
Notas para revisión (se eliminan en la versión final):
1. El notebook 17 ya existe; también escribe los cuadros en `tesis/latex/cuadros/` y `tesis/borrador/cuadros/`, que el Cuadro A.1 resume como `tesis/latex/figuras/`. Ajustar la celda si se quiere más detalle.
2. Las tablas completas de regresión de M3 y M5 irán en un Apéndice E después de la corrida de referencia, que agregará su exportación al notebook 16.
3. Si el programa pide declarar el uso de asistentes de inteligencia artificial, la nota va en el Apéndice A.
4. Las rutas de salida de los notebooks 02, 03 y 09 se tomaron de las carpetas del repositorio; confirmarlas al ejecutar la corrida de referencia.
-->
