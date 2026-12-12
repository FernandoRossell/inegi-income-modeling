# 1. Base de datos {#sec:datos}

En este capítulo describo los datos que utilicé, cómo los transformé en bases aptas para el modelado y qué problemas encontré en el camino. Lo organicé siguiendo el orden en que trabajé:

1. la fuente y por qué la elegí;
2. la estructura de los microdatos;
3. las revisiones sucesivas con las que construí las bases;
4. los retos que enfrenté y cómo los resolví;
5. el universo de análisis;
6. la limpieza y el tratamiento de valores extremos;
7. lo que mostró la exploración descriptiva.

Todo el código está en los notebooks del repositorio; aquí solo los refiero.

## 1.1 La fuente y por qué la elegí {#sec:fuente}

Utilicé la **Encuesta Nacional de Ingresos y Gastos de los Hogares (ENIGH)** del Instituto Nacional de Estadística y Geografía, en sus levantamientos de 2018, 2020, 2022 y 2024 [@inegi_enigh2018; @inegi_enigh2020; @inegi_enigh2022; @inegi_enigh2024]. Según su documentación, el diseño muestral de la encuesta tiene cuatro características [@inegi_diseno2024]:

- es probabilístico;
- es estratificado;
- es multietápico;
- es por conglomerados.

La unidad última de selección es la vivienda y la unidad de observación es el hogar. Sus estimaciones están diseñadas para los niveles nacional y estatal, con cortes urbano y rural.

**Por qué la ENIGH.** Elegí esta encuesta por tres razones:

- **Ingreso detallado:** registra el ingreso de cada persona por fuente y concepto, lo que me permitió aislar el ingreso laboral.
- **Información de contexto:** en la misma encuesta están las características laborales del trabajo principal y el contexto del hogar y de la vivienda.
- **Comparabilidad:** los cuatro levantamientos pertenecen a la misma serie, así que es posible compararlos con cuidado.

**Por qué cuatro levantamientos.** Quería saber si los factores asociados al ingreso laboral eran los mismos a lo largo de un periodo de cambios fuertes:

- **2018:** es el último levantamiento antes de la pandemia y de los aumentos al salario mínimo que comenzaron en 2019.
- **2020:** se levantó durante la pandemia.
- **2022:** refleja la recuperación.
- **2024:** es el levantamiento más reciente.

Con los cuatro cortes podía comparar la magnitud de cada determinante antes, durante y después de ese periodo. Lo que buscaba encontrar era:

- si la prima educativa, la brecha de género, la ventaja del empleo formal y las diferencias territoriales se mantenían, se ampliaban o se cerraban;
- si esos cambios eran distintos entre el norte y el sur del país y entre el campo y la ciudad.

Cada levantamiento es un **corte transversal** independiente: la ENIGH no da seguimiento a las mismas personas ni a los mismos hogares entre años. Por eso todas mis comparaciones temporales son entre poblaciones, no entre individuos. Tampoco trasladé automáticamente de un año a otro las decisiones exploratorias que tomé con un solo año.

## 1.2 Estructura de los microdatos {#sec:estructura}

Cada levantamiento se publica como un conjunto de tablas en formato CSV: 12 en 2018 y 17 en 2024. Los archivos crudos de los cuatro años ocupan alrededor de 2 GB. Para esta investigación trabajé con las seis tablas que concentran la información de ingresos, personas, trabajos, hogares y viviendas (Cuadro 1.1).

| Tabla | 2018 | 2020 | 2022 | 2024 | Variables comparables en los cuatro años |
| --- | ---: | ---: | ---: | ---: | ---: |
| `viviendas` | 73,405 | 87,754 | 88,823 | 90,324 | 60 |
| `hogares` | 74,647 | 89,006 | 90,102 | 91,414 | 124 |
| `concentradohogar` | 74,647 | 89,006 | 90,102 | 91,414 | 124 |
| `poblacion` | 269,206 | 315,743 | 309,684 | 308,598 | 163 |
| `trabajos` | 139,933 | 164,876 | 165,006 | 164,325 | 56 |
| `ingresos` | 348,487 | 394,912 | 397,182 | 391,563 | 17 |

: Registros por tabla y levantamiento, y variables presentes y equivalentes en los cuatro años. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 01. {#tbl:registros}

Las tablas están en **niveles de observación distintos** y se relacionan por llaves (Cuadro 1.2). Comprobé que ninguna llave tuviera duplicados y que toda unidad "hija" tuviera a su unidad "padre" en los cuatro años. Los máximos observados fueron:

- 25 personas en un hogar;
- 2 trabajos por persona;
- 14 registros de ingreso por persona.

| Tabla | Unidad | Llave | Relación |
| --- | --- | --- | --- |
| `viviendas` | Vivienda | `folioviv` | Una vivienda, uno o más hogares |
| `hogares` | Hogar | `folioviv` + `foliohog` | Un hogar, una o más personas |
| `concentradohogar` | Hogar (agregados oficiales) | `folioviv` + `foliohog` | Uno a uno con `hogares` |
| `poblacion` | Persona | `folioviv` + `foliohog` + `numren` | Una persona, cero o más trabajos e ingresos |
| `trabajos` | Trabajo de una persona | + `id_trabajo` | Hasta dos por persona |
| `ingresos` | Persona y concepto de ingreso | + `clave` | Hasta catorce por persona |

: Niveles de observación y relaciones entre tablas. Fuente: elaboración propia con base en la documentación de la ENIGH [@inegi_descripcion_bd]; notebook 04. {#tbl:relaciones}

Esta estructura implica el primer riesgo del proyecto. Como una persona puede tener varios trabajos y varios registros de ingreso, unir directamente `poblacion` con `trabajos` e `ingresos` **multiplica** a las personas y sus montos. La sección 1.4 explica cómo lo evité.

> **Implementación:** notebooks 01 (`01_revision_1_eda`) y 04 (`04_relaciones_entre_bases`).

## 1.3 Cómo construí las bases: revisiones sucesivas {#sec:revisiones}

No construí las bases de una sola vez. Avancé por **revisiones**: en cada una validaba lo hecho, documentaba lo que encontraba y corregía antes de continuar. El Cuadro 1.3 resume el recorrido; los párrafos siguientes explican qué aprendí en cada etapa.

| Etapa | Notebooks | Qué hice | Qué obtuve |
| --- | --- | --- | --- |
| Revisión 1: inventario | 01 | Apilé las tablas de los cuatro años y comparé sus columnas | 544 variables comparables de 667 |
| Revisión 2: limpieza y geografía | 02 | Corregí tipos de datos y uní el catálogo geográfico | Entidad y municipio para el 100% de los hogares |
| Revisión 3: decodificación | 03 | Extraje catálogos código–etiqueta de la documentación oficial | 263 variables decodificadas |
| Revisión 4: relaciones y bases | 04–05 | Validé llaves y cardinalidades; agregué trabajos e ingresos a nivel persona | Base de personas (1,203,231) y base de hogares (345,169) |
| Exploración | 06–09 | Tablero exploratorio, análisis regional, calidad de datos y desigualdad | Brechas descriptivas e índice de Gini |
| Intentos descartados | 10–11 | Deflactor común y diseño muestral formal | Excluidos del alcance principal |
| Base de determinantes | 12 | Definí el universo de análisis de cada año | Cuatro bases de 120 mil a 142 mil personas |

: Etapas de construcción de los datos. Fuente: elaboración propia; notebooks 01 a 12 y documentos `reports/revisión 1.md` a `reports/revisión 4.md`. {#tbl:etapas}

**Revisión 1: qué se puede comparar.** Al apilar los cuatro años encontré cambios de nombre en 2024, por ejemplo `aten_hosp`, que pasó a llamarse `hospital`. Los homologué solo cuando confirmé que medían lo mismo. De 667 combinaciones de tabla y variable conservé 544 presentes y equivalentes en los cuatro años. Las 123 restantes las dejé fuera del conjunto longitudinal, por ejemplo:

- las de discapacidad, que cambiaron de estructura después de 2018;
- las que solo aparecen en 2024.

En esta revisión mi variable de interés todavía era el ingreso laboral del **hogar**. Más adelante entendí que la pregunta de investigación es sobre personas, y cambié la unidad de análisis a la persona.

**Revisión 2: tipos de datos y geografía.**
- **Tipos de datos:** 208 variables de código traían artefactos de lectura, como `1.0` en lugar de `1`, en casi 12 millones de celdas. Los corregí respetando el ancho documentado de cada código.
- **Catálogo geográfico:** uní el catálogo de áreas geoestadísticas del INEGI [@inegi_ageeml] mediante la clave de entidad y municipio, con coincidencia del 100% en los cuatro años.
- **Límite municipal:** la mediana de hogares por municipio en la muestra es de solo 34 a 40, así que el municipio no sirve como nivel de inferencia. Por eso el análisis territorial usa la región, la entidad y el tamaño de localidad.

**Revisión 3: decodificación.** Las tablas traen códigos, no etiquetas. A partir de las fichas de variables de la documentación oficial de cada año extraje 4,406 pares código–etiqueta para 431 variables. Decodifiqué 263 variables sin códigos sin catalogar. Las variables con códigos fuera de catálogo, como los años de compra de bienes del hogar, quedaron para revisión manual y no las usé.

**Revisión 4: relaciones y bases analíticas.**
- **Agregación antes de unir:** resumí `trabajos` e `ingresos` a una fila por persona y solo entonces uní todo a la tabla de personas, verificando en cada unión que no cambiara el número de filas.
- **Trabajo principal:** tomé el de menor `id_trabajo`. A nivel persona conservé el número de trabajos y las horas.
- **Bases resultantes:** una base de personas (1,203,231 filas, una por persona y año) y una de hogares (345,169 filas).
- **Coincidencia con el INEGI:** comparé mis reconstrucciones contra las variables oficiales. El número de integrantes coincidió exactamente en el 99.87% de los hogares y la edad del jefe en el 100%. Cuando existe una variable oficial, la conservo como referencia principal.

**Exploración (notebooks 06 a 09) e intentos descartados (10 y 11).** Con las bases listas hice un tablero exploratorio, un análisis regional, un diagnóstico de calidad y un análisis de desigualdad (sección 1.7). Exploré también dos caminos que después excluí del alcance principal, aunque no los considero incorrectos:

- un deflactor común para expresar montos en pesos de 2024;
- una réplica del diseño muestral con el método *jackknife* por conglomerados.

La sección 1.4 explica por qué. Ambos se conservan en el repositorio con su documentación.

**Base de determinantes (notebook 12).** Finalmente preparé una base por año con el universo de análisis (sección 1.5). Esta etapa también fue iterativa. Cuando el modelado mostró que faltaban la ocupación y el sector (capítulo 2), regresé a los notebooks 05 y 12 para recuperar esos códigos de la tabla `trabajos`. Verifiqué que las columnas previas de las bases quedaran idénticas.

> **Implementación:** notebooks 01 a 05 y 12; bitácoras en `reports/revisión 1.md` a `reports/revisión 4.md`.

## 1.4 Retos que enfrenté y cómo los resolví {#sec:retos}

### 1.4.1 Uniones que duplican personas

Como explico en la sección 1.2, `trabajos` e `ingresos` tienen varias filas por persona.

- **Solución:** agregué ambas tablas a nivel persona **antes** de cualquier unión.
- **Validación:** exigí en cada unión una relación de muchos a uno y verifiqué que el número de filas no cambiara.
- **Resultado:** ninguna llave final tiene duplicados.

### 1.4.2 Etiquetas contaminadas y catálogos que cambian

**Etiquetas dañadas.** Algunas etiquetas vienen dañadas en los archivos fuente. Por ejemplo:
- en la seguridad social de 2020 y 2022, la etiqueta del código 2 aparece como texto invertido mezclado con otra descripción (*"No nóicpircseD .0202 y"*);
- en 2024 ocurre algo similar con el estado conyugal, la autoadscripción étnica y el parentesco;
- la asistencia escolar de 2020 y 2022 tenía dañada la etiqueta "No".

Si hubiera comparado por etiqueta, habría creado categorías falsas.

**Catálogos que cambian.** Además, algunos catálogos cambian entre levantamientos:
- en 2024 el código 08 de escolaridad pasó a significar *Especialidad* y desplazó a Maestría y Doctorado;
- la ocupación pasa de la clasificación SINCO 2011 a SINCO 2019 [@inegi_sinco2011; @inegi_sinco2019];
- el sector de actividad pasa de SCIAN 2013 a SCIAN 2018 [@inegi_scian2013; @inegi_scian2018].

**Solución.** Homologué **por código**, no por etiqueta. Cada código se coteja contra su etiqueta esperada, y la ejecución se detiene si aparece un código no catalogado. Para que las categorías fueran comparables entre años:
- usé la ocupación a nivel de división (nueve grupos SINCO);
- usé el sector en once agrupaciones amplias;
- agrupé la escolaridad en ocho niveles, con Especialidad, Maestría y Doctorado dentro de Posgrado.

### 1.4.3 Faltantes que no son faltantes, y ceros que sí son datos

Para cada variable con faltantes definí primero su **universo de aplicación**, y solo después interpreté el faltante. Distinguí entre faltantes estructurales, compatibles con un mecanismo aleatorio y potencialmente informativos [@little2019]. Encontré tres situaciones:

- **Faltantes estructurales.** Casi todos los faltantes importantes se explican por el cuestionario. Por ejemplo:
  - el estado conyugal no se pregunta a menores de 12 años;
  - el contrato solo existe para trabajadores subordinados con pago.

  Dentro de su universo, esas variables están completas. No imputé ningún valor.
- **Personas sin trabajo principal.** Entre 3.5% y 4.9% de las personas con ingreso laboral no reportan un trabajo principal. Verifiqué que esa condición coincide exactamente con tener 0 horas y 0 trabajos registrados. En lugar de imputarlas o descartarlas, les asigné una categoría explícita, *No aplica: sin trabajo principal*.
- **Ceros legítimos.** El ingreso laboral igual a cero no es un faltante: el 94.7% de las personas sin trabajo reportado tiene ingreso laboral cero. Mantuve los ceros como dato. El universo de análisis, sin embargo, se limita a ingresos positivos (sección 1.5).

### 1.4.4 ¿Pesos nominales o pesos de 2024?

Para comparar niveles de ingreso entre años hay que deflactar. En el notebook 10 construí un deflactor común por año, calibrado para que el ingreso corriente promedio de los hogares reprodujera la cifra oficial en pesos de 2024. Los factores resultantes fueron:

| Año | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| Factor | 1.3504 | 1.2602 | 1.1051 | 1.0000 |

: Factor anual para expresar montos en pesos de 2024, usado solo como referencia descriptiva. Fuente: elaboración propia; notebook 10 y `docs/deflactores_precios_2024.csv`. {#tbl:deflactor}

El factor está calibrado con el ingreso **del hogar**, y no verifiqué que fuera válido para el ingreso laboral **individual**. Por eso decidí:

- **Modelar con el ingreso nominal trimestral.** No pierdo nada al hacerlo, porque el modelo trabaja con diferencias de logaritmos. Si todos los ingresos de un año se multiplican por un mismo factor de precios $k$, la diferencia $\ln(k y_1) - \ln(k y_2) = \ln y_1 - \ln y_2$ no cambia. Las brechas porcentuales son comparables entre años sin deflactar; los niveles en pesos no lo son.
- **Usar el factor solo como referencia descriptiva.** No lo apliqué en ningún modelo.

### 1.4.5 Diseño muestral y ponderadores

La ENIGH incluye un factor de expansión, estratos de diseño y unidades primarias de muestreo. Dos detalles de la documentación fueron importantes:

- **Dónde está el factor.** En 2018 y 2020 el factor solo aparece en las tablas de vivienda y de hogar. Desde 2022 aparece en todas. Para mantener la consistencia, cada persona hereda el factor de su hogar.
- **Doble ponderación.** Multiplicar ese factor por el número de integrantes sobre filas que ya son personas infla la población entre 4.3 y 4.5 veces. Lo verifiqué y lo evité.

Con el factor correcto, la base representa entre 123.9 millones de personas (2018) y 130.3 millones (2024).

En el notebook 11 implementé una aproximación del diseño complejo con el método *jackknife* por conglomerados. Las réplicas no son las oficiales y la validación externa quedó pendiente, así que la excluí del flujo principal. Por eso:

- los modelos usan errores estándar **agrupados por hogar** (capítulo 2);
- la sensibilidad a los ponderadores se evalúa al final del análisis (capítulo 3).

### 1.4.6 La escala geográfica

El municipio tiene muy pocas observaciones para hacer inferencia (sección 1.3). Por eso usé tres escalas:

- **Región:** las cuatro regiones que usa el Banco de México en sus reportes regionales (Norte, Centro Norte, Centro y Sur) [@banxico_regiones].
- **Tamaño de localidad:** cuatro categorías:
  - menos de 2,500 habitantes;
  - 2,500 a 14,999;
  - 15,000 a 99,999;
  - 100,000 o más.

  Lo incluí porque forma parte de la lógica de estratificación del propio INEGI [@inegi_diseno2024].
- **Entidad federativa:** solo para los efectos estatales, con una corrección por el ruido muestral (capítulo 2).

> **Implementación:** notebooks 02, 03, 05, 08, 10 y 11; criterios de faltantes en `reports/calidad_faltantes_y_ceros.md`.

## 1.5 Universo de análisis y variable de respuesta {#sec:universo}

**Unidad de análisis.** La persona de **18 años o más con ingreso laboral o de negocio trimestral positivo**, en cada levantamiento.

**Variable de respuesta.** El ingreso laboral y de negocio trimestral de la persona, en pesos nominales. Lo construí sumando sus registros de la tabla `ingresos` con las claves P001 a P022 y P067 a P081, que corresponden a los ingresos por trabajo y por negocios propios. En el capítulo 2 justifico modelarlo en logaritmos.

**Por qué ingresos positivos.** Condicionar a ingresos positivos responde a la pregunta de qué se asocia con el **monto** del ingreso de quien lo percibe. No modela quién llega a tener ingreso laboral. Esa decisión de participación, especialmente relevante para la brecha de género, queda como limitación.

El Cuadro 1.5 muestra cómo se llega a la muestra de cada año.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| Personas en la ENIGH | 269,206 | 315,743 | 309,684 | 308,598 |
| De 18 años o más | 181,923 | 219,914 | 217,375 | 218,828 |
| Con ingreso laboral o de negocio positivo | 120,054 | 139,394 | 141,514 | 141,579 |
| Excluidas por la regla de plausibilidad | 0 | 0 | 0 | 1 |
| **Muestra de análisis** | **120,054** | **139,394** | **141,514** | **141,578** |
| Hogares de las personas en la muestra | 67,807 | 79,365 | 80,217 | 80,872 |
| Población representada (millones, con factor) | 56.0 | 56.3 | 59.5 | 61.1 |

: Flujo del universo de análisis por año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebooks 12 y 15. {#tbl:universo}

El Cuadro 1.6 describe la muestra de cada año. Destacan cuatro rasgos:

- **Ingreso:** la mediana nominal pasa de 14,434 pesos trimestrales en 2018 a 24,246 en 2024. Con el factor de la sección 1.4.4, la mediana de 2018 equivale a unos 19,500 pesos de 2024.
- **Escolaridad:** la composición se desplaza hacia niveles más altos.
- **Composición estable:** la participación de mujeres, la de cada región y la inserción laboral cambian poco.
- **Cola derecha:** es muy larga. El percentil 99 ronda los 110 mil a 155 mil pesos, pero el máximo llega a varios millones.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| **Ingreso laboral trimestral (pesos nominales)** | | | | |
| Percentil 25 | 6,750 | 6,049 | 9,984 | 12,433 |
| Mediana | 14,434 | 14,674 | 19,565 | 24,246 |
| Percentil 75 | 23,503 | 24,408 | 31,547 | 38,225 |
| Percentil 99 | 111,387 | 113,478 | 143,204 | 154,663 |
| Máximo | 3,684,098 | 10,688,918 | 6,854,754 | 17,021,739 |
| **Composición (%)** | | | | |
| Mujeres | 40.2 | 40.3 | 41.7 | 41.9 |
| Región Norte | 22.0 | 22.1 | 22.7 | 22.7 |
| Región Centro Norte | 29.9 | 29.8 | 29.3 | 29.6 |
| Región Centro | 25.6 | 25.7 | 25.5 | 25.2 |
| Región Sur | 22.5 | 22.4 | 22.5 | 22.6 |
| Localidad rural (menos de 2,500 hab.) | 36.7 | 37.2 | 36.9 | 37.5 |
| Localidad urbana grande (100,000 hab. o más) | 36.6 | 36.1 | 36.8 | 38.5 |
| Primaria o menos | 28.4 | 26.3 | 24.0 | 22.9 |
| Secundaria | 30.4 | 30.0 | 29.7 | 29.7 |
| Media superior, técnica o normal | 23.5 | 24.5 | 25.4 | 25.5 |
| Licenciatura o posgrado | 17.7 | 19.3 | 20.8 | 21.8 |
| Trabajo subordinado | 73.5 | 71.2 | 73.8 | 74.1 |
| Trabajo independiente | 22.3 | 23.9 | 22.7 | 22.2 |
| Sin trabajo principal | 4.3 | 4.9 | 3.5 | 3.7 |

: Descripción de la muestra de análisis por año, antes de la regla de plausibilidad; estadísticos muestrales sin ponderar. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebooks 12 y 15. {#tbl:descriptivos}

> **Implementación:** notebook 12 (`12_preparacion_base_determinantes`), ejecutado una vez por año. La homologación de categorías se valida en el notebook 15.

## 1.6 Limpieza, valores extremos y discrepancias {#sec:limpieza}

### 1.6.1 Una cola derecha muy larga

La distribución del ingreso laboral es fuertemente asimétrica (Figura 1.1). En escala original tiene una cola derecha muy larga. En escala logarítmica la masa se concentra alrededor de la mediana, pero aparece una cola izquierda larga de ingresos muy pequeños.

![Distribución del ingreso laboral trimestral en 2024, en escala original (truncada en el percentil 99 solo para la visualización) y en escala logarítmica. Fuente: elaboración propia con datos de la ENIGH 2024 (INEGI); notebook 12.](../../reports/figures/preparacion_determinantes/2024/target_hist_original_log.png){#fig:distribucion}

### 1.6.2 Por qué no recorté las colas

Una salida tentadora para "estabilizar" la varianza era eliminar los valores más altos y más bajos de cada grupo. **No lo hice.** Eliminar observaciones según el valor de la variable dependiente trunca la muestra y sesga los coeficientes [@hausman1977]. Además, sube el ajuste de manera artificial, porque quita precisamente lo que el modelo no logra explicar. Los valores extremos legítimos se atienden con estimadores robustos y cuantílicos (capítulo 2), no borrándolos.

### 1.6.3 La regla de plausibilidad

Sí excluí un caso evidente, mediante una regla única y documentada. Dentro de cada año calculé un puntaje robusto sobre el logaritmo del ingreso, usando la mediana y la desviación absoluta mediana en lugar de la media y la desviación estándar, que los propios extremos distorsionan [@rousseeuw1993; @leys2013]:

$$z_i = \frac{\ln y_i - \operatorname{mediana}(\ln y)}{1.4826\,\operatorname{MAD}(\ln y)},$$

y excluí los registros con $z_i > 8$. La constante 1.4826 hace que la MAD sea comparable con la desviación estándar bajo normalidad.

La regla excluye **un solo registro** (Cuadro 1.7 y Figura 1.2): una persona que en 2024 reporta 17.0 millones de pesos trimestrales, 2.8 veces el siguiente valor más alto, con $z = 8.38$. En los demás años ningún caso supera el umbral; el puntaje máximo está entre 6.5 y 7.3.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| Puntaje robusto máximo | 6.46 | 7.03 | 7.34 | 8.38 |
| Ingreso máximo (millones de pesos) | 3.68 | 10.69 | 6.85 | 17.02 |
| Razón entre el máximo y el segundo valor | 1.20 | 1.78 | 1.08 | 2.85 |
| Registros excluidos | 0 | 0 | 0 | 1 |
| Registros con $z < -8$ (conservados) | 60 | 28 | 110 | 113 |

: Regla de plausibilidad por año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:plausibilidad}

![Puntaje robusto del logaritmo del ingreso por año y umbral de la regla de plausibilidad. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15.](../../reports/figures/especificacion_validacion_fuera_muestra/plausibilidad_z_robusto.png){#fig:plausibilidad}

Debo ser transparente en tres puntos:

- **El umbral se fijó después de ver el caso.** Por eso lo presento como una decisión documentada y no como una prueba estadística. El perfil del registro es económicamente posible: un empleador de 62 años, con licenciatura, en una empresa de 11 a 50 personas.
- **Su influencia es casi nula en el modelo logarítmico.** El $R^2$ pasa de 0.44207 a 0.44213; por distancia de Cook [@cook1977] ocupa el lugar 329. En cambio, en un modelo en pesos es la observación más influyente: con él el $R^2$ es 0.070 y sin él 0.136. Esto ilustra lo frágil que sería modelar en niveles (capítulo 2).
- **La regla es de una sola cola.** Los ingresos muy bajos ($z < -8$, entre 28 y 113 casos por año) son plausibles: trabajos de pocas horas o pagos esporádicos. Por eso los conservé.

Apliqué una sola corrección adicional: las horas trabajadas se acotan a 112 a la semana, 16 horas por siete días. Afecta entre 433 y 612 registros por año.

### 1.6.4 Discrepancias que revisé

Además de los casos ya descritos, tres comparaciones me sirvieron para detectar problemas o descartarlos:

- **Integrantes del hogar.** El número de integrantes reconstruido desde `poblacion` coincide con el oficial en el 99.87% de los hogares; la diferencia máxima es de 6 personas. Conservé la variable oficial.
- **Hogares sin registros de ingreso.** En 250 hogares el conteo de personas con registros de ingreso salía vacío. Verifiqué que esos hogares sí tienen integrantes y que ninguno tiene registros de ingreso, así que el valor correcto es cero y no un faltante.
- **Índice de Gini.** Mi Gini nacional del ingreso corriente de los hogares queda entre 1.8 y 2.4 puntos por debajo del que reporta el Banco de México para 2018, 2020 y 2022, y hasta 3.2 puntos en una región [@banxico_gini2024]. La diferencia no proviene de mis bases: el cálculo directo sobre `concentradohogar` da exactamente el mismo valor. Al cambiar la unidad de distribución, la discrepancia disminuye. Esto sugiere que la diferencia está en la definición del ingreso y de la unidad que usan esas estimaciones. No forcé la coincidencia; la registro como reproducción parcial.

> **Implementación:** notebooks 05, 08, 09 y 15 (sección de plausibilidad y la tabla `influencia_exclusion.csv`).

## 1.7 Lo que mostró la exploración descriptiva {#sec:exploracion}

Antes de modelar exploré la desigualdad y las brechas territoriales con estadísticos ponderados por el factor de expansión. Dos resultados orientaron el resto del trabajo.

**La desigualdad del ingreso de los hogares disminuyó en las cuatro regiones.** El Gini nacional del ingreso corriente de los hogares pasó de 43.8 en 2018 a 42.6 en 2020, 41.3 en 2022 y 40.1 en 2024. La caída ocurre en las cuatro regiones (Figura 1.3). El Sur, la región más desigual en 2018, sigue siéndolo en 2024.

![Índice de Gini del ingreso corriente de los hogares por región del Banco de México, 2018–2024, ponderado con el factor de expansión. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 09.](../../reports/figures_documentacion/gini_regiones_2018_2024.png){#fig:gini}

**Las brechas territoriales son grandes.** En 2024 la mediana del ingreso corriente per cápita de las personas que viven en localidades de 100,000 habitantes o más duplica aproximadamente la de quienes viven en localidades de menos de 2,500 (Figura 1.4). Entre regiones, la mediana del Norte es casi el doble de la del Sur.

![Mediana ponderada del ingreso corriente per cápita del hogar por tamaño de localidad, 2024, distribuido entre personas. Fuente: elaboración propia con datos de la ENIGH 2024 (INEGI); notebook 09.](../../reports/figures_documentacion/gradiente_tam_loc_2024.png){#fig:gradiente}

Estas brechas son **descriptivas**: comparan poblaciones con escolaridad, ocupaciones y estructuras de edad distintas. La pregunta que motiva los capítulos siguientes es cuánto de esas diferencias se mantiene cuando se compara a personas con características semejantes. También importa cómo cambió esa parte "no explicada" entre 2018 y 2024. Responderla requiere un modelo de regresión, que es el tema del capítulo 2.

> **Implementación:** notebooks 06 (tablero exploratorio), 07 (análisis regional) y 09 (desigualdad territorial).

## 1.8 Síntesis del capítulo

Al terminar esta etapa contaba con:

- **Cuatro bases anuales** de personas adultas con ingreso laboral positivo, de 120 mil a 142 mil observaciones cada una, construidas sin duplicar registros.
- **Categorías homologadas por código** entre años, con validaciones que detienen la ejecución ante cualquier código inesperado.
- **Faltantes interpretados según su universo**, sin imputaciones, y una regla de plausibilidad que excluye un solo caso.
- **Un conjunto de decisiones documentadas:**
  - ingreso nominal;
  - errores agrupados por hogar en lugar del diseño muestral completo;
  - región, tamaño de localidad y entidad como escalas geográficas.

Tres rasgos de los datos condicionan la interpretación de todo lo que sigue:

- los montos son nominales;
- las estimaciones principales no usan los ponderadores;
- solo observo a quien tiene ingreso laboral positivo.

<!--
Notas para revisión (se eliminan en la versión final):
1. Confirmar con el catálogo de la ENIGH la descripción de las claves P001-P022 y P067-P081.
2. Las cifras de las figuras de la sección 1.7 se leen de las gráficas; el notebook 17 generará las tablas exactas.
3. La Figura 1.1 la regenera el notebook 17 en PDF vectorial; las Figuras 1.2 a 1.4 se copian como PNG de los notebooks 15 y 09, porque sus datos no se exportaron como tabla.
4. Las referencias del INEGI y del Banco de México están marcadas para verificar en tesis/latex/referencias.bib.
-->
