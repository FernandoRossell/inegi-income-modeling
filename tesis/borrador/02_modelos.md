# 2. Modelos, regresiones y verificación de supuestos {#sec:modelos}

En este capítulo presento los modelos que estimé, en el orden en que los fui construyendo. Para cada uno explico qué buscaba, qué encontré y qué cambié a partir de ello. Incluyo las pruebas con las que verifiqué los supuestos de la regresión y los arreglos que adopté cuando un supuesto fallaba. Los resultados sustantivos, es decir, qué se asocia con el ingreso y cómo cambió entre 2018 y 2024, van en el capítulo 3.

El recorrido tuvo tres etapas, cada una con su notebook:

1. un primer modelo de diagnóstico con el levantamiento de 2024 (notebook 13);
2. un modelo común para los cuatro años, con el que probé si los determinantes cambiaban en el tiempo (notebook 14);
3. una escalera de especificaciones evaluada fuera de muestra, que llevó al modelo final (notebook 15).

La interpretación del modelo final y sus pruebas de robustez están en el notebook 16 y se presentan en el capítulo 3.

## 2.1 Punto de partida: la ecuación de ingresos de Mincer {#sec:mincer}

La referencia teórica del modelo es la ecuación de ingresos de @mincer1974, que relaciona el logaritmo del ingreso con la escolaridad y la experiencia laboral:

$$\ln w_i = \beta_0 + \beta_1 S_i + \beta_2 X_i + \beta_3 X_i^2 + u_i, \qquad \beta_2 > 0,\ \beta_3 < 0.$$

En ella, $S_i$ son los años de escolaridad y $X_i$ la experiencia. El coeficiente $\beta_1$ se interpreta como el rendimiento de un año adicional de escuela, y los signos de $\beta_2$ y $\beta_3$ describen un perfil cóncavo: el ingreso crece con la experiencia, pero a una tasa cada vez menor. Es la especificación más usada en economía laboral para describir los determinantes del ingreso [@heckman2006].

**Por qué en logaritmos.** Elegí el logaritmo por dos razones:

- **Lectura porcentual:** el coeficiente de una variable binaria se traduce en una diferencia porcentual con $100[\exp(\beta) - 1]$.
- **Comparabilidad entre años:** como expliqué en la sección 1.4.4, las diferencias de logaritmos no dependen del nivel de precios. Por eso puedo comparar brechas entre años sin deflactar.

En la sección 2.6.2 verifico con el perfil de Box–Cox que esta escala es adecuada para los datos.

**Cómo extendí la ecuación.** Mi modelo parte de la ecuación de Mincer, con cuatro cambios:

- **Escolaridad por niveles:** uso el nivel educativo concluido en lugar de los años de escolaridad. Los años solo se pueden aproximar con la ENIGH, y la prima por nivel es más fácil de interpretar.
- **Edad en lugar de experiencia:** la experiencia potencial depende de esos mismos años aproximados. En la sección 2.5.2 muestro que con la edad el ajuste es prácticamente igual.
- **Variables adicionales:** agrego características laborales, del hogar y del territorio.
- **Interacciones:** permito que algunas asociaciones dependan del sexo, de la edad, del tipo de trabajo o del territorio.

**Variable dependiente y estimación.** La variable dependiente es $\ln(1+y_i)$, con $y_i$ el ingreso laboral y de negocio trimestral nominal de la persona (sección 1.5). Estimé cada modelo por mínimos cuadrados ordinarios (MCO), por separado para cada año. Los errores estándar están agrupados por hogar [@liang1986; @cameron2015], porque las personas de un mismo hogar comparten choques que el modelo no observa, como el lugar donde viven, sus redes o un negocio familiar.

Todos los coeficientes son **asociaciones condicionadas**, no efectos causales. El modelo no tiene una estrategia de identificación, y variables omitidas como la habilidad o la calidad de la educación pueden sesgarlos [@angrist2009].

Implementé todo en Python, con `statsmodels` para la estimación y las pruebas [@seabold2010] y `scikit-learn` para la partición de la muestra y los diagnósticos complementarios [@pedregosa2011].

## 2.2 Herramientas utilizadas {#sec:herramientas}

El Cuadro 2.1 reúne los modelos y las herramientas que usé, para qué sirvió cada uno y en qué notebook está. Las secciones siguientes los presentan en orden.

| Modelo o herramienta | Para qué lo usé | Notebooks |
| --- | --- | --- |
| *Modelos de la media condicional* | | |
| MCO en pesos y en logaritmo, 2024 | Primer diagnóstico: elegir la escala y revisar supuestos | 13 |
| MCO anual con una especificación común (M0) | Comparar los cuatro años con las mismas variables y referencias | 14 |
| MCO combinado con interacciones con año y pruebas de Wald | Probar si los coeficientes cambiaron entre años | 14 |
| Escalera de especificaciones M0 a M5 | Mejorar la especificación sin sobreajustar | 15 |
| M3 (sin ocupación ni sector) | Medir la asociación total de la escolaridad | 15 y 16 |
| M5 (modelo final) y M5 con entidad | Determinantes del ingreso y efectos estatales | 15 y 16 |
| *Estimadores alternativos y extensiones* | | |
| Mínimos cuadrados generalizados factibles (FGLS) por estrato | Precisión ante varianza distinta por grupo | 15 |
| Estimador robusto de Huber | Sensibilidad a residuos extremos | 15 y 16 |
| Regresión cuantílica | Asociaciones en distintos puntos de la distribución | 15 y 16 |
| Ecuaciones separadas por subordinación y por tamaño de localidad | Diferencias entre grupos en todos los coeficientes | 15 y 16 |
| Contracción bayesiana empírica | Corregir el ruido muestral de los efectos estatales | 15 |
| *Diagnóstico y lectura* | | |
| Validación cruzada agrupada por hogar | Medir el ajuste fuera de muestra | 13 y 15 |
| RESET, Breusch–Pagan, Jarque–Bera, GVIF y distancia de Cook | Verificar los supuestos de la regresión | 13 y 15 |
| Componentes principales y árbol de regresión | Diagnóstico complementario de las variables | 13 |
| Perfil de Box–Cox | Justificar la escala logarítmica | 15 y 16 |
| Corrección de Duan | Expresar predicciones en pesos promedio | 15 |
| Efectos promedio contrafactuales y corrección de Holm | Interpretar el modelo con interacciones y probar cambios | 16 |
| MCO ponderado y errores agrupados por UPM | Sensibilidad a los ponderadores y al diseño muestral | 14 y 16 |

: Modelos y herramientas utilizados. Fuente: elaboración propia; notebooks 13 a 16. {#tbl:herramientas}

## 2.3 El primer modelo: diagnóstico con 2024 {#sec:diagnostico2024}

Empecé con un solo año, el más reciente, para conocer el comportamiento de los datos antes de comparar levantamientos. Lo que decidiera con 2024 no se trasladaría automáticamente a otros años (sección 1.1).

**Una primera versión que corregí.** La primera versión de este diagnóstico tenía tres problemas que encontré al revisarla:

- **Mezclaba niveles de observación:** incluía variables del hogar, como la escolaridad y el sexo de la jefatura, el tamaño del hogar y el número de menores, junto a las de la persona. Para quien es jefe o jefa del hogar, esas variables repiten sus propias características.
- **No tenía criterios explícitos:** planeaba seleccionar variables por su significancia en 2024, lo que funcionaba como una caja negra.
- **No verificaba los supuestos:** no revisaba de forma sistemática los supuestos de la regresión.

La corregí en tres sentidos:

- **Variables de la persona:** dejé solo variables individuales, laborales y territoriales.
- **Criterios explícitos:** fijé criterios de selección (sustantivos, de granularidad, de calidad, de redundancia, de aporte y de parsimonia) sin selección automática por pasos.
- **Diagnóstico completo:** agregué los resúmenes completos de `statsmodels` y las pruebas y gráficas estándar de los supuestos, en pesos y en logaritmo.

**Especificación.** El modelo incluye doce variables:

- edad, sexo y nivel educativo;
- parentesco y lengua indígena;
- número de trabajos y horas trabajadas;
- seguridad social, subordinación y contrato;
- región y tamaño de localidad.

En total son 52 columnas más el intercepto. Separé la muestra en entrenamiento (80% de los hogares) y validación (20%), asignando hogares completos para que ninguno quedara repartido entre ambas partes. Estimé la misma especificación con el ingreso en pesos y con su logaritmo.

| | Ingreso en pesos | $\ln(1+\text{ingreso})$ |
| --- | ---: | ---: |
| $R^2$ | 0.067 | 0.457 |
| $R^2$ ajustado | 0.067 | 0.456 |
| RMSE, entrenamiento | 65,829 | 0.888 |
| RMSE, validación | 41,555 | 0.906 |
| Jarque–Bera | 7.45 × 10^12 | 96,584 |
| Breusch–Pagan | 29.7 (p 0.99) | 11,864 (p < 0.001) |
| RESET | 516 | 4,135 |
| Observaciones con distancia de Cook > 4/n | 727 | 5,959 |
| Apalancamiento máximo | 1.000 | 0.334 |

: Primer modelo de diagnóstico, 2024: la misma especificación en pesos y en logaritmo. Entrenamiento con 113,173 personas (64,697 hogares) y validación con 28,406 (16,175 hogares). RMSE en la escala de cada modelo. Fuente: elaboración propia con datos de la ENIGH 2024 (INEGI); notebook 13. {#tbl:diagnostico13}

![Gráficas de diagnóstico del primer modelo, 2024: (a) ingreso en pesos; (b) logaritmo del ingreso. Fuente: elaboración propia con datos de la ENIGH 2024 (INEGI); notebook 13.](../../reports/figures/regresion_diagnostico/2024/individual_principal/ols_nominal_diagnosticos.png){#fig:diagnostico13}

El Cuadro 2.2 y la Figura 2.1 resumen lo que aprendí:

- **La escala en pesos no funciona.** El modelo en pesos explica 6.7% de la varianza; el mismo modelo en logaritmo, 45.7%. En pesos, los residuos están dominados por la cola derecha, hay observaciones con apalancamiento de 1 y la prueba de Jarque–Bera llega a $7.45 \times 10^{12}$. La prueba de Breusch–Pagan no rechaza la homocedasticidad en pesos, pero no porque la varianza sea constante: unos cuantos residuos enormes dominan la regresión auxiliar de la prueba. En logaritmo los residuos son mucho más simétricos.
- **La varianza no es constante.** En logaritmo, la prueba de Breusch–Pagan rechaza con claridad la homocedasticidad. Por eso uso errores estándar robustos, agrupados por hogar.
- **La forma funcional es incorrecta.** La prueba RESET rechaza en ambas escalas: alguna variable no se relaciona linealmente con el ingreso. Esto motivó la exploración de la forma funcional del notebook 15 (sección 2.5.2).
- **La colinealidad alta tiene una explicación.** El GVIF ajustado es menor que 1.34 en todas las variables, salvo en subordinación (2.75) y contrato (2.65). La causa es el diseño del cuestionario: sus categorías *No aplica* se solapan, porque quien no tiene trabajo principal tampoco tiene contrato. La resolví después reparametrizando estas variables (secciones 2.6.4 y 2.8).
- **No hay sobreajuste.** El error de validación en logaritmo (0.906) es apenas mayor que el de entrenamiento (0.888).

Como diagnóstico complementario estimé un análisis de componentes principales y un árbol de regresión:

- **Componentes principales:** los dos primeros explican solo 41% de la varianza de los regresores. No hay una estructura de pocas dimensiones que justificara reemplazar las variables por componentes.
- **Árbol de regresión:** las variables que más reducen su error de validación son el nivel educativo, el contrato y las horas trabajadas, lo que coincide con la regresión.

> **Implementación:** notebook 13 (`13_regresion_diagnostico_determinantes`), ejecutado solo para 2024.

## 2.4 Un modelo común para los cuatro años {#sec:modelocomun}

El siguiente paso fue estimar la misma especificación en los cuatro levantamientos, con las mismas variables, categorías y referencias. La especificación tiene dos versiones:

- **Núcleo:** edad, horas y número de trabajos; sexo, lengua indígena, seguridad social, subordinación, contrato y tamaño de localidad; y la región.
- **Ampliada:** el núcleo más el nivel educativo homologado en ocho categorías, con Secundaria como referencia.

La escolaridad requirió una homologación por código: en 2024 el código 08 pasó a significar Especialidad (sección 1.4.2). Agrupé Especialidad, Maestría y Doctorado en Posgrado, siguiendo la clasificación de la Secretaría de Educación Pública. Normal y Técnica o comercial quedaron como grupos separados.

**Tres formas de estimar.** Con esta especificación estimé:

1. **Modelos anuales:** un MCO por año.
2. **Modelo combinado con efectos de año:** los cuatro años juntos, con un intercepto distinto para cada año.
3. **Modelo combinado con interacciones:** cada regresor interactuado con el año, con errores agrupados por hogar y año. Con este modelo probé, mediante pruebas de Wald, si cada coeficiente cambió entre levantamientos.

Como sensibilidades estimé:

- la versión en pesos;
- la versión con entidad federativa en lugar de región;
- una versión ponderada con el factor de expansión;
- errores estándar HC3 [@mackinnon1985], que son robustos a la heterocedasticidad pero no al agrupamiento.

Llamo **M0** a la versión ampliada en logaritmo. El Cuadro 2.3 presenta sus coeficientes.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| Intercepto | 9.3823*** | 9.2134*** | 9.7809*** | 9.8321*** |
| | (0.0599) | (0.0520) | (0.0638) | (0.0564) |
| Edad (años) | 0.0037*** | 0.0036*** | 0.0028*** | 0.0016*** |
| | (0.0003) | (0.0002) | (0.0002) | (0.0002) |
| Horas trabajadas a la semana | 0.0168*** | 0.0171*** | 0.0167*** | 0.0171*** |
| | (0.0002) | (0.0002) | (0.0002) | (0.0002) |
| Número de trabajos | −0.0418*** | −0.0666*** | −0.0247** | −0.0207** |
| | (0.0106) | (0.0101) | (0.0096) | (0.0095) |
| *Persona (ref.: hombre; no habla lengua indígena)* | | | | |
| Mujer | −0.3968*** | −0.3900*** | −0.3909*** | −0.3644*** |
| | (0.0061) | (0.0058) | (0.0053) | (0.0051) |
| Habla lengua indígena | −0.2489*** | −0.2850*** | −0.2306*** | −0.2675*** |
| | (0.0139) | (0.0134) | (0.0125) | (0.0121) |
| *Trabajo (ref.: sin seguridad social; no subordinado; sin contrato)* | | | | |
| Con seguridad social | 0.2999*** | 0.2794*** | 0.2699*** | 0.2799*** |
| | (0.0073) | (0.0073) | (0.0067) | (0.0066) |
| Trabajo subordinado | −0.8485*** | −0.8059*** | −0.9888*** | −0.7623*** |
| | (0.0564) | (0.0485) | (0.0613) | (0.0537) |
| Sin trabajo principal | −0.3710*** | −0.2925*** | −0.5000*** | −0.5299*** |
| | (0.0262) | (0.0229) | (0.0264) | (0.0252) |
| Con contrato escrito | 0.3357*** | 0.4538*** | 0.3282*** | 0.3108*** |
| | (0.0065) | (0.0064) | (0.0057) | (0.0057) |
| Contrato: no aplica | −1.2634*** | −1.2418*** | −1.3658*** | −1.1393*** |
| | (0.0563) | (0.0482) | (0.0611) | (0.0534) |
| *Escolaridad (ref.: Secundaria)* | | | | |
| Sin escolaridad o inicial | −0.4953*** | −0.3766*** | −0.4664*** | −0.4352*** |
| | (0.0188) | (0.0192) | (0.0192) | (0.0196) |
| Primaria | −0.1514*** | −0.1247*** | −0.1498*** | −0.1643*** |
| | (0.0082) | (0.0083) | (0.0080) | (0.0079) |
| Media superior | 0.0802*** | 0.0606*** | 0.0647*** | 0.0620*** |
| | (0.0077) | (0.0074) | (0.0069) | (0.0064) |
| Normal | 0.5730*** | 0.5359*** | 0.4734*** | 0.3895*** |
| | (0.0495) | (0.0436) | (0.0405) | (0.0500) |
| Técnica o comercial | 0.2266*** | 0.1824*** | 0.1904*** | 0.1214*** |
| | (0.0159) | (0.0155) | (0.0145) | (0.0159) |
| Licenciatura o profesional | 0.5266*** | 0.4604*** | 0.4420*** | 0.3907*** |
| | (0.0091) | (0.0086) | (0.0076) | (0.0073) |
| Posgrado | 1.1624*** | 1.1139*** | 1.0474*** | 0.9027*** |
| | (0.0205) | (0.0188) | (0.0167) | (0.0159) |
| *Región (ref.: Centro)* | | | | |
| Centro Norte | 0.0375*** | 0.1284*** | 0.0988*** | 0.0786*** |
| | (0.0078) | (0.0077) | (0.0071) | (0.0069) |
| Norte | 0.0916*** | 0.2041*** | 0.2094*** | 0.1833*** |
| | (0.0085) | (0.0082) | (0.0075) | (0.0073) |
| Sur | −0.2575*** | −0.1942*** | −0.1520*** | −0.1484*** |
| | (0.0094) | (0.0089) | (0.0081) | (0.0079) |
| *Tamaño de localidad (ref.: 100,000 habitantes o más)* | | | | |
| 15,000 a 99,999 habitantes | −0.0524*** | −0.0216** | −0.0375*** | −0.0615*** |
| | (0.0091) | (0.0090) | (0.0080) | (0.0080) |
| 2,500 a 14,999 habitantes | −0.1001*** | −0.0577*** | −0.0967*** | −0.1231*** |
| | (0.0096) | (0.0094) | (0.0085) | (0.0085) |
| Menos de 2,500 habitantes | −0.2255*** | −0.1043*** | −0.1794*** | −0.2243*** |
| | (0.0075) | (0.0072) | (0.0067) | (0.0064) |
| Personas | 120,054 | 139,394 | 141,514 | 141,579 |
| Hogares | 67,807 | 79,365 | 80,217 | 80,872 |
| $R^2$ | 0.446 | 0.429 | 0.426 | 0.442 |

: Modelo común de los cuatro años (M0): coeficientes de la regresión de $\ln(1+\text{ingreso})$ y errores estándar agrupados por hogar entre paréntesis. *** p < 0.01, ** p < 0.05, * p < 0.1. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 14. {#tbl:regresionM0}

**Lo que mostró este modelo:**

- **La escolaridad importa.** Agregarla sube el $R^2$ de 0.393–0.414 a 0.426–0.446. En pesos, el mismo modelo explica entre 6.4% y 11.3% de la varianza.
- **Los coeficientes cambian entre años.** La prueba conjunta de las 69 interacciones con año rechaza la igualdad ($\chi^2_{69} = 1{,}566.8$, $p < 0.001$). La única variable cuyo coeficiente no cambia es la de horas trabajadas ($\chi^2_3 = 3.6$, $p = 0.31$). Por eso estimé un modelo por año y no uno solo para todo el periodo.
- **Algunos coeficientes no se pueden leer por separado.** Los coeficientes de *Trabajo subordinado* (de −0.76 a −0.99) y de *Contrato: no aplica* (de −1.14 a −1.37) son grandes y negativos, pero no se interpretan solos. Un trabajador independiente tiene la categoría *No aplica* en contrato, y uno subordinado sin contrato tiene *Sí* en subordinación. La diferencia entre ellos combina ambos coeficientes: en 2024 es $-0.762 + 1.139 = 0.377$ en logaritmo. En el modelo final resolví esto con un contraste conjunto (sección 2.8).
- **La edad lineal esconde un perfil curvo.** El coeficiente de la edad es muy pequeño (de 0.002 a 0.004 por año), pero el ingreso sube con fuerza en la juventud y baja después de los 50 (Figura 2.2). Una recta promedia ambos tramos.

Volví a ejecutar este notebook completo más adelante y sus resultados fueron idénticos, byte por byte, a los de la primera ejecución. Fue la primera prueba de reproducibilidad del flujo.

Con todo, el $R^2$ quedaba estancado alrededor de 0.43–0.45. Había dos causas: la forma lineal de la edad y las horas, y variables relevantes que el modelo no incluía, como la ocupación, el sector, el estado conyugal y el tamaño de la empresa. Ambas fueron el punto de partida del notebook 15.

> **Implementación:** notebook 14 (`14_comparacion_temporal_determinantes`); contrato de comparación en `reports/contrato_analisis_temporal.md`.

## 2.5 Mejorar la especificación: la escalera M0–M5 {#sec:escalera}

Para mejorar el modelo sin perder control sobre cada cambio, construí una **escalera de especificaciones anidadas**: cada peldaño agrega un grupo de variables o transformaciones al anterior. Fijé las transformaciones y los bloques antes de estimar, y evalué cada peldaño en los cuatro años. El Cuadro 2.4 resume los peldaños y su ajuste fuera de muestra; las secciones siguientes explican cada uno.

| Modelo | Agrega a la anterior | Parámetros | 2018 | 2020 | 2022 | 2024 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| M0 | Modelo común del notebook 14 | 24 | 0.446 | 0.429 | 0.426 | 0.442 |
| M1 | Edad cuadrática, *spline* de horas y dos o más trabajos | 29 | 0.493 | 0.471 | 0.472 | 0.485 |
| M2 | Grados aprobados dentro del nivel | 30 | 0.495 | 0.473 | 0.474 | 0.487 |
| M3 | Parentesco, estado conyugal, etnia, alfabetismo, tamaño de empresa, estrato y hogar | 52 | 0.512 | 0.490 | 0.492 | 0.504 |
| M4 | Ocupación (9 divisiones) y sector (11 grupos) | 72 | 0.535 | 0.510 | 0.515 | 0.528 |
| **M5** | Cinco bloques de interacciones (modelo final) | 115 | **0.545** | **0.518** | **0.524** | **0.536** |
| M5-E | M5 con entidad en lugar de región | 131 | 0.549 | 0.522 | 0.532 | 0.543 |
| M4-X | M4 con experiencia potencial en lugar de edad | 72 | 0.535 | 0.510 | 0.516 | 0.529 |

: Escalera de especificaciones: $R^2$ de validación cruzada de cinco pliegues agrupada por hogar. M5-E y M4-X son variantes, no peldaños. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:escalera}

### 2.5.1 Cómo comparé las especificaciones

Usé dos tipos de criterios:

- **Dentro de muestra:** el $R^2$, el $R^2$ ajustado, el criterio de información de Akaike (AIC) [@akaike1974] y el bayesiano (BIC) [@schwarz1978]. Con unas 140 mil observaciones, el BIC cobra $\ln n \approx 11.9$ por cada parámetro adicional, así que es mucho más exigente que el AIC, que cobra 2.
- **Fuera de muestra:** el $R^2$ de **validación cruzada** de cinco pliegues [@stone1974]. Dividí los hogares en cinco grupos. Para cada grupo, estimé el modelo con los otros cuatro y predije el ingreso de las personas del grupo excluido:

$$R^2_{CV} = 1 - \frac{\sum_k \sum_{i \in \mathcal H_k} \big(y_i - \hat y_i^{(-k)}\big)^2}{\sum_k \sum_{i \in \mathcal H_k} \big(y_i - \bar y^{(-k)}\big)^2}.$$

  Agrupar por hogar evita que el error de validación sea demasiado optimista: si algunos miembros de un hogar quedan en entrenamiento y otros en validación, el modelo "conoce" parte de lo que debe predecir. Usé los mismos pliegues para todas las especificaciones de un año, de modo que las diferencias entre modelos son comparaciones pareadas.

La validación cruzada no sustituye a las pruebas de significancia: mide la capacidad de generalizar del modelo.

### 2.5.2 Forma funcional (M1)

Exploré la relación de cada variable continua con el ingreso mediante suavizados LOWESS [@cleveland1979] en los cuatro años (Figura 2.2).

![Relación entre el logaritmo del ingreso y la edad, las horas trabajadas y los años de escolaridad, por año, estimada con suavizados LOWESS. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15.](../../reports/figures/especificacion_validacion_fuera_muestra/lowess_forma_funcional.png){#fig:lowess}

Los suavizados muestran tres patrones:

- **Edad:** el ingreso sube rápidamente hasta los 30 a 40 años y baja después de los 50. Es el perfil cóncavo que predice la ecuación de Mincer.
- **Horas:** el ingreso trimestral crece hasta la jornada completa, de 40 a 48 horas semanales, y se aplana después.
- **Patrón común:** las formas son las mismas en los cuatro años, aunque los niveles nominales cambian.

Con base en esto adopté tres transformaciones:

- **Edad:** un polinomio cuadrático centrado en 40 años, $e_i = (\text{edad}_i - 40)/10$ y $e_i^2$. El centrado reduce la colinealidad entre los dos términos.
- **Horas:** un *spline* lineal, es decir, una recta por tramos, con nudos en 20, 40, 48 y 60 horas. Los nudos tienen sentido institucional:
  - 20 horas, el tiempo parcial;
  - 40 horas, la semana laboral común;
  - 48 horas, la jornada máxima semanal diurna del artículo 61 de la Ley Federal del Trabajo;
  - 60 horas, las horas extra prolongadas.
- **Dos o más trabajos:** un indicador. Junto con la categoría de quienes no tienen trabajo principal, contiene la misma información que el número de trabajos, así que M0 queda anidado en M1.

**La alternativa de Mincer.** Probé también la experiencia potencial, $X_i = \max(\text{edad}_i - S_i - 6,\ 0)$, con su cuadrado en lugar de la edad. Los años de escolaridad $S_i$ los aproximé a partir del nivel y el grado aprobados. El ajuste fuera de muestra fue prácticamente igual: la diferencia de $R^2_{CV}$ es menor que 0.001 (Cuadro 2.4). Conservé la edad porque no depende de esa aproximación.

### 2.5.3 Escolaridad dentro del nivel (M2)

Primero intenté agregar los años totales de escolaridad junto con los niveles educativos. El resultado fue absurdo: el GVIF de los años fue de 21 y la licenciatura apareció con una prima negativa en 2024. La razón es que los años totales son casi una función del nivel, de modo que con ambos en el modelo los niveles solo miden desviaciones respecto de una recta.

La solución fue usar los **grados aprobados respecto al grado típico de conclusión del nivel**. Por ejemplo, una persona con dos años aprobados de licenciatura tiene $-2$, porque la licenciatura típica se concluye en el cuarto año. Así:

- los niveles conservan su lectura de prima por concluir el nivel frente a Secundaria concluida;
- el nuevo término mide la asociación de cada grado adicional dentro del nivel.

Con este cambio, el GVIF de la variable bajó a 1.3.

### 2.5.4 Variables antes excluidas, ocupación y sector (M3 y M4)

**M3: variables antes excluidas.** Este peldaño agrega variables que hasta entonces había dejado fuera, todas homologadas por código entre años:

- parentesco con la jefatura y estado conyugal;
- autoadscripción indígena y alfabetismo;
- tamaño de la empresa;
- estrato socioeconómico del hogar;
- integrantes del hogar, menores de edad y personas de 65 años o más.

**M4: ocupación y sector.** Este peldaño agrega la división ocupacional (nueve grupos SINCO) y el sector de actividad (once grupos SCIAN) del trabajo principal. Para incluirlas tuve que recuperar sus códigos de la tabla `trabajos` (sección 1.3).

Varias de estas variables solo existen para quien tiene trabajo principal, así que sus categorías *No aplica* duplican la de subordinación. Esas columnas exactamente redundantes se eliminan con una factorización QR que deja registro de cada eliminación: una en M3 y tres en M4.

**Un mal control.** La ocupación es en parte **resultado** de la escolaridad: una licenciatura da acceso a ocupaciones profesionales. Al controlar por la ocupación, el modelo absorbe parte de la prima educativa, un caso de lo que @angrist2009 llaman *mal control*. En 2024, la prima de la licenciatura frente a Secundaria es de 43.4% en M3 y de 27.4% en M4; en 2018, de 64.7% y 38.4%. Por eso leo la **asociación total de la escolaridad en M3**, y uso M4 y M5 para el resto de los determinantes.

### 2.5.5 Interacciones (M5)

Una interacción permite que la asociación de una variable dependa de otra; por ejemplo, que la brecha de género cambie con la edad. Agregar todas las interacciones posibles multiplicaría los parámetros sin respaldo teórico. Por eso definí siete **bloques**, cada uno con una hipótesis:

- **Género × ciclo de vida:** la brecha de género se amplía con la edad, el matrimonio y la crianza [@goldin2014; @blau2017].
- **Escolaridad × edad:** los perfiles de ingreso son más empinados con más escolaridad [@heckman2006].
- **Región × tamaño de localidad:** la penalización rural no es igual en el norte que en el sur.
- **Escolaridad × territorio:** la prima educativa es mayor en mercados urbanos densos [@glaeser2001].
- **Género × territorio:** la brecha de género varía con la estructura productiva regional.
- **Ocupación × tamaño de localidad:** una misma ocupación se paga distinto en el campo y en la ciudad.
- **Inserción laboral:** la relación entre horas e ingreso y la asociación de la seguridad social difieren entre asalariados e independientes.

**Una regla declarada antes de ver resultados.** Con 140 mil observaciones, casi cualquier interacción resulta estadísticamente significativa. Por eso fijé de antemano una regla: un bloque entra al modelo final si, **en los cuatro años**, reduce el BIC y aumenta el $R^2$ de validación cruzada. Exigir los cuatro años evita que una selección hecha con un levantamiento se traslade a los demás. Agregué cada bloque por separado a M4 (Cuadro 2.5).

| Bloque | Términos | Parámetros | ΔBIC (mín. a máx.) | ΔR²cv × 1000 (mín. a máx.) | Entra a M5 |
| --- | --- | ---: | ---: | ---: | --- |
| Género × ciclo de vida | sexo × edad, estado conyugal y menores en el hogar | 7 | −417 a −291 | 1.25 a 1.73 | Sí |
| Escolaridad × edad | nivel educativo × edad | 14 | −666 a −467 | 1.97 a 3.00 | Sí |
| Región × localidad | región × tamaño de localidad | 9 | −324 a −120 | 0.72 a 1.58 | Sí |
| Escolaridad × territorio | nivel educativo × región y × tamaño de localidad | 42 | 269 a 396 | −0.11 a 0.43 | No |
| Género × territorio | sexo × región y × tamaño de localidad | 6 | −464 a −131 | 0.67 a 1.75 | Sí |
| Ocupación × localidad | división ocupacional × tamaño de localidad | 30 | 112 a 160 | 0.44 a 0.56 | No |
| Inserción laboral | subordinación × seguridad social y × horas | 7 | −924 a −598 | 2.42 a 3.32 | Sí |

: Evaluación de los bloques de interacción, cada uno agregado por separado a M4 en los cuatro años. Un bloque entra si en los cuatro años reduce el BIC y aumenta el $R^2$ de validación cruzada. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:bloques}

Cinco bloques cumplieron la regla. Los de escolaridad × territorio y ocupación × localidad no la cumplieron, aunque sus pruebas de Wald fueron significativas ($p < 0.001$): empeoran el BIC en los cuatro años y casi no mejoran la predicción. Es un buen ejemplo de que, con una muestra grande, significancia estadística y mejora del modelo son preguntas distintas. El modelo final, **M5**, es M4 más los cinco bloques seleccionados, con 115 parámetros.

### 2.5.6 Resultado de la escalera

![Escalera de especificaciones: $R^2$ ajustado, $R^2$ de validación cruzada y cambio del BIC frente a M0, por año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15.](../../reports/figures/especificacion_validacion_fuera_muestra/escalera_especificaciones.png){#fig:escalera}

El Cuadro 2.4 y la Figura 2.3 muestran el resultado. El $R^2$ fuera de muestra pasa de 0.426–0.446 en M0 a 0.518–0.545 en M5, y a 0.522–0.549 con la entidad en lugar de la región. Por peldaño, la ganancia fue:

- **M1, forma funcional:** de 0.042 a 0.047, la mayor de todas;
- **M2, grados dentro del nivel:** de 0.002 a 0.003;
- **M3, variables antes excluidas:** de 0.016 a 0.018;
- **M4, ocupación y sector:** de 0.020 a 0.024;
- **M5, interacciones:** de 0.008 a 0.010.

**No hay sobreajuste.** En todos los modelos y años, el $R^2$ ajustado y el $R^2$ de validación cruzada difieren en menos de 0.001, y la desviación estándar del $R^2$ entre pliegues es de 0.002 a 0.007.

> **Implementación:** notebook 15 (`15_especificacion_validacion_fuera_muestra`), secciones 4 a 7.

## 2.6 Verificación de supuestos y arreglos {#sec:supuestos}

No todos los supuestos del modelo lineal tienen la misma consecuencia:

- **Forma funcional:** si falla, los coeficientes están sesgados y el ajuste es menor del alcanzable.
- **Homocedasticidad y normalidad:** si fallan, solo se afecta la **inferencia**, no los coeficientes ni el $R^2$. Con una muestra tan grande, la normalidad de los errores es poco relevante para la inferencia, por el teorema central del límite.

Por eso los arreglos que mejoran el ajuste son los de forma funcional y variables omitidas (sección 2.5). Los demás mejoran la precisión y la validez de los errores estándar. El Cuadro 2.6 resume cada supuesto, la prueba con que lo verifiqué, el resultado y el arreglo que adopté.

| Supuesto | Prueba | Resultado | Arreglo |
| --- | --- | --- | --- |
| Forma funcional correcta | RESET [@ramsey1969]; residuos parciales | Rechaza en todos los modelos; el estadístico baja de 2,835–4,009 en M0 a 962–1,319 en M5 | Edad cuadrática, *spline* de horas e interacciones |
| Escala adecuada de la variable dependiente | Perfil de Box–Cox [@box1964] | $\hat\lambda$ de 0.22 a 0.25; el logaritmo captura de 88% a 94% de la ganancia de transformar | Logaritmo como escala principal; $\lambda = 0.25$ como sensibilidad |
| Exogeneidad | No se puede contrastar con estos datos | — | Lectura como asociaciones condicionadas |
| Sin colinealidad exacta ni severa | Rango de la matriz; GVIF [@foxmonette1992] | GVIF ajustado menor que 1.43, salvo subordinación (3.40) y contrato (2.95) | Eliminación registrada de columnas redundantes; edad centrada; grados relativos; contraste conjunto de inserción laboral |
| Varianza constante | Breusch–Pagan robusto [@breusch1979; @koenker1981] | Rechaza en todos los años, sobre todo entre asalariados e independientes | Errores agrupados por hogar; FGLS; ecuaciones separadas; Duan por grupo |
| Errores independientes entre personas | Estructura de la muestra | Las personas de un hogar comparten choques | Errores agrupados y validación cruzada por hogar |
| Errores normales | Jarque–Bera [@jarque1980]; gráfica Q-Q | Rechaza; asimetría de −0.80 a −0.91 y curtosis de 6.4 a 7.7 en M5 | Inferencia asintótica; estimadores de Huber y cuantílico |
| Sin observaciones que dominen el ajuste | Distancia de Cook [@cook1977]; apalancamiento | Un registro implausible en 2024 (sección 1.6.3) | Regla de plausibilidad; sin recorte de colas |
| Media correcta al volver a pesos | Calibración fuera de muestra | La predicción ingenua subestima la media en 18% a 22% | Corrección de Duan por grupo |

: Supuestos de la regresión: prueba, resultado y arreglo. Fuente: elaboración propia; notebooks 13 y 15. {#tbl:supuestos}

### 2.6.1 Forma funcional

La prueba RESET agrega al modelo potencias de los valores ajustados y contrasta si mejoran el ajuste. Su estadístico bajó a menos de la mitad entre M0 y M5, lo que confirma que la nueva forma funcional captura estructura que antes se omitía. Sigue rechazando, lo cual es esperable con 140 mil observaciones: cualquier desviación, por pequeña que sea, resulta significativa. Las gráficas de residuos parciales del notebook 15 muestran que la curva cuadrática de la edad y el *spline* de horas siguen de cerca a los datos.

### 2.6.2 ¿Es adecuada la escala logarítmica?

La familia de transformaciones de @box1964 permite preguntar a los datos qué escala necesitan:

$$y^{(\lambda)} = \frac{y^\lambda - 1}{\lambda}\quad (\lambda \neq 0), \qquad y^{(0)} = \ln y.$$

Con $\lambda = 1$ el ingreso queda en pesos, con $\lambda = 0.5$ en raíz cuadrada y con $\lambda = 0$ en logaritmo. Estimé el valor de $\lambda$ que maximiza la verosimilitud del modelo M4 y comparé la verosimilitud de las tres escalas de referencia (Cuadro 2.7 y Figura 2.4).

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| *Valor óptimo de λ* | | | | |
| Sin regresores | 0.25 | 0.25 | 0.26 | 0.30 |
| Condicional a M4 | 0.22 | 0.22 | 0.22 | 0.25 |
| *Pérdida de log-verosimilitud frente al óptimo* | | | | |
| Logaritmo (λ = 0) | −12,789 | −14,864 | −14,952 | −17,831 |
| Raíz cuadrada (λ = 0.5) | −20,196 | −23,958 | −23,601 | −16,574 |
| Nivel (λ = 1) | −165,789 | −230,935 | −201,822 | −155,260 |
| Ganancia de transformar que captura el logaritmo (%) | 92.3 | 93.6 | 92.6 | 88.5 |
| *Asimetría de los residuos* | | | | |
| Logaritmo | −0.82 | −0.80 | −0.82 | −0.91 |
| λ óptimo | 0.46 | 0.49 | 0.59 | 0.60 |
| Raíz cuadrada | 4.53 | 6.03 | 5.20 | 3.68 |
| Nivel | 47.8 | 120.6 | 68.1 | 49.5 |

: Perfil de Box–Cox: qué tan lejos queda cada escala de la transformación óptima. La pérdida es la caída de log-verosimilitud frente a $\hat\lambda$. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:boxcox}

![Perfil de log-verosimilitud de Box–Cox condicional a M4, por año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15.](../../reports/figures/especificacion_validacion_fuera_muestra/perfil_box_cox.png){#fig:boxcox}

El resultado **no** demuestra que el logaritmo sea la transformación óptima. Con esta muestra, la verosimilitud rechaza cualquier valor exacto de $\lambda$: el intervalo de 95% es más angosto que el paso de 0.01 de la rejilla. Lo que sí muestra, y sostiene mi elección, es lo siguiente:

1. **El ingreso en pesos no es una escala defendible.** Es la escala más lejana al óptimo, y la asimetría de sus residuos va de 48 a 121.
2. **Los datos piden una transformación fuertemente compresiva.** $\hat\lambda$ está entre 0.22 y 0.25, mucho más cerca del logaritmo que del nivel.
3. **El logaritmo recupera casi toda la ganancia de transformar:** entre 88.5% y 93.6% de la mejora en verosimilitud que hay entre el nivel y el óptimo.
4. **Es la escala interpretable con residuos menos asimétricos.** En logaritmo la asimetría es moderada (de −0.80 a −0.91); en raíz cuadrada sigue siendo claramente positiva (de 3.7 a 6.0).
5. **Es la única con lectura porcentual y comparable entre años.** Con una $\hat\lambda$ distinta para cada año, los coeficientes de cada levantamiento estarían en escalas diferentes.

El costo del logaritmo es que separa mucho los ingresos muy bajos del resto, lo que deja una asimetría negativa en los residuos. Lo atendí con estimadores que no dependen de la normalidad, Huber y la regresión cuantílica (sección 2.7). Además, en el capítulo 3 reviso si los resultados cambian al usar $\lambda = 0.25$.

### 2.6.3 Varianza no constante

La varianza de los residuos difiere mucho entre grupos. La prueba de Breusch–Pagan en su versión robusta de @koenker1981 rechaza la homocedasticidad tanto entre estratos territoriales como entre asalariados e independientes. La diferencia más grande es la segunda (Figura 2.5): la desviación estándar residual de los independientes, de 1.17 a 1.27, casi duplica la de los asalariados, de 0.60 a 0.70. Tiene sentido: el ingreso de un asalariado es un salario pactado, mientras que el de un independiente mezcla el pago al trabajo, al capital del negocio y al riesgo.

![Distribución del logaritmo del ingreso por condición de subordinación en el trabajo principal, por año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15.](../../reports/figures/especificacion_validacion_fuera_muestra/densidad_log_ingreso_subordinacion.png){#fig:densidad}

La heterocedasticidad no sesga los coeficientes de MCO, pero sí invalida los errores estándar convencionales. Probé tres arreglos:

- **Errores agrupados por hogar.** Son robustos a la heterocedasticidad y a la correlación dentro del hogar. Los adopté para toda la inferencia.
- **Mínimos cuadrados generalizados factibles (FGLS).** Pondera cada observación por la inversa de la varianza residual de su grupo; usé 48 grupos, formados por región, tamaño de localidad y subordinación. Redujo los errores estándar de la mayoría de los coeficientes entre 10% y 21%, pero no los de subordinación, contrato y seguridad social. Como predice la teoría, no mejoró el ajuste: el $R^2$ de validación cruzada bajó entre 0.003 y 0.005. Lo conservé como evidencia de precisión, no como estimador principal.
- **Ecuaciones separadas** para asalariados e independientes (sección 2.7).

### 2.6.4 Colinealidad

El factor de inflación de varianza generalizado (GVIF) de @foxmonette1992 mide cuánto se infla la varianza de un grupo de coeficientes por su correlación con el resto de los regresores. Su versión ajustada, $\text{GVIF}^{1/(2\,gl)}$, permite comparar bloques de distinto tamaño. En M4, todos los bloques tienen un GVIF ajustado menor que 1.43, salvo subordinación (3.40) y contrato (2.95). Como en el notebook 13, su origen es el solapamiento de las categorías *No aplica*, no un problema de los datos. Por eso, al interpretar, no leo estas variables por separado, sino con un contraste conjunto de **inserción laboral** (sección 2.8).

### 2.6.5 Normalidad e influencia

La prueba de Jarque–Bera rechaza la normalidad de los residuos en todos los modelos. La asimetría es negativa, de −0.80 a −0.91 en M5, por la cola de ingresos muy bajos, y la curtosis va de 6.4 a 7.7. Con 140 mil observaciones, esto no afecta la validez asintótica de la inferencia, pero sí indica que la media condicional no describe bien las colas. Por eso complementé MCO con la regresión cuantílica.

En cuanto a la influencia, el único caso que dominaba el ajuste era el registro implausible de 2024, que traté con la regla de plausibilidad de la sección 1.6.3. Ninguna otra observación tiene una influencia desproporcionada en la escala logarítmica.

> **Implementación:** notebook 15, secciones 8 y 9; diagnósticos de 2024 en el notebook 13.

## 2.7 Estimadores alternativos y extensiones {#sec:alternativos}

Además de MCO, estimé variantes del modelo para saber qué tanto dependen las conclusiones del estimador y de la especificación. El Cuadro 2.8 compara su ajuste fuera de muestra.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| M5 estimado por MCO (modelo final) | 0.545 | 0.518 | 0.524 | 0.536 |
| M5 con entidad en lugar de región | 0.549 | 0.522 | 0.532 | 0.543 |
| M5 estimado por FGLS por estrato | 0.541 | 0.515 | 0.520 | 0.532 |
| Ecuaciones separadas por tamaño de localidad | 0.547 | 0.519 | 0.527 | 0.539 |
| *Subordinados:* M5 conjunto | 0.550 | 0.545 | 0.537 | 0.551 |
| *Subordinados:* ecuación propia | 0.564 | 0.558 | 0.553 | 0.568 |
| *Independientes:* M5 conjunto | 0.526 | 0.472 | 0.492 | 0.496 |
| *Independientes:* ecuación propia | 0.548 | 0.492 | 0.513 | 0.517 |

: Ajuste fuera de muestra de las variantes del modelo final ($R^2$ de validación cruzada agrupada por hogar). Las filas de subordinados e independientes se comparan sobre las mismas personas y pliegues. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:variantes}

**Estimador de Huber.** Un M-estimador [@huber1964] reemplaza el cuadrado de los residuos por una función que crece más despacio en las colas, de modo que limita la influencia de los residuos grandes. Usé la constante convencional $c = 1.345$, que conserva 95% de eficiencia si los errores son normales. Sobre M4:

- reduce el peso de alrededor de 24% de las observaciones;
- sus coeficientes son cercanos a los de MCO, salvo la brecha de género, que es menor (−20.6% frente a −25.1% en 2024);
- no mejora el ajuste fuera de muestra (0.522 frente a 0.528 en 2024).

Lo uso para verificar qué resultados resisten a los valores extremos.

**Regresión cuantílica.** Modela los cuantiles condicionales del ingreso en lugar de la media [@koenker1978]. Estimé los cuantiles 0.1, 0.5 y 0.9 en los cuatro años, y además 0.25 y 0.75 en 2024. Tiene tres propiedades útiles:

- **Robustez:** depende del signo de los residuos, no de su magnitud.
- **Equivarianza:** su predicción en pesos es exacta, sin corrección de Duan.
- **Lectura distributiva:** si una variable tiene un coeficiente mayor en el cuantil 0.9 que en el 0.1, se asocia con más dispersión del ingreso.

Su pseudo-$R^1$ [@koenker1999] va de 0.27 a 0.45. Sus errores estándar usan el ancho de banda de @hall1988.

**Ecuaciones separadas para asalariados e independientes.** Estimar el modelo por separado equivale a permitir que todos los coeficientes difieran entre ambos grupos. Mejora el ajuste fuera de muestra en los dos grupos y en los cuatro años (Cuadro 2.8). Las pruebas de Wald rechazan en los cuatro años la igualdad de los coeficientes de horas, seguridad social, edad y sexo entre grupos, y la de escolaridad en tres de cuatro. Estas pruebas son aproximadas, porque un hogar puede tener un miembro asalariado y otro independiente.

**Ecuaciones separadas por tamaño de localidad.** Apenas mejoran a M5, entre 0.001 y 0.003 de $R^2_{CV}$. Una prueba de Wald del tipo de @chow1960 rechaza la igualdad entre localidades de:

- el coeficiente de seguridad social, en los cuatro años;
- los de escolaridad y horas, en tres de cuatro años;
- el de sexo, solo en 2020.

El perfil de edad no difiere en ningún año. Por eso basta con las interacciones territoriales de M5.

**Entidad federativa y contracción bayesiana empírica.** Sustituir la región por la entidad mejora el ajuste entre 0.004 y 0.007. Las entidades con poca muestra podrían tener efectos ruidosos, así que estimé una contracción bayesiana empírica [@efron1975], con la varianza entre entidades estimada por el método de @dersimonian1986. Cada efecto se acerca a la media en proporción a su imprecisión. La contracción promedio fue de 1.3% a 2.2%, con un máximo de 3.4%: los efectos estatales son precisos y no reflejan ruido muestral. Antes había intentado un modelo mixto con intercepto aleatorio por entidad, pero su estimación no convergió de manera confiable con 140 mil observaciones.

**Retransformación a pesos.** El modelo predice el logaritmo del ingreso. Volver a pesos con $e^{x'\hat\beta} - 1$ subestima la media, porque el promedio de una exponencial es mayor que la exponencial del promedio (desigualdad de Jensen). @duan1983 propone multiplicar la predicción por el promedio de los residuos exponenciados, $\hat s = \frac1n\sum_i e^{\hat u_i}$. Como la varianza difiere entre grupos, un solo factor no basta [@manning1998], así que estimé uno por combinación de subordinación y tamaño de localidad. El Cuadro 2.9 muestra el resultado fuera de muestra:

- la predicción ingenua subestima la media en 18% a 22%;
- un factor global la sobreestima en 14% a 17%;
- el factor por grupo deja la media calibrada con un error de 4% a 5%.

| | 2018 | 2020 | 2022 | 2024 |
| --- | ---: | ---: | ---: | ---: |
| *Media predicha / media observada* | | | | |
| Predicción ingenua | 0.797 | 0.780 | 0.798 | 0.824 |
| Duan con un factor global | 1.142 | 1.171 | 1.135 | 1.139 |
| Duan por subordinación × localidad | 1.045 | 1.052 | 1.036 | 1.043 |
| *$R^2$ en pesos* | | | | |
| Predicción ingenua | 0.143 | 0.077 | 0.100 | 0.166 |
| Duan con un factor global | 0.136 | 0.063 | 0.095 | 0.149 |
| Duan por subordinación × localidad | 0.168 | 0.093 | 0.126 | 0.190 |

: Retransformación de las predicciones del modelo final a pesos nominales, evaluada fuera de muestra. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 15. {#tbl:duan}

El $R^2$ en pesos es bajo por construcción, porque la cola derecha domina la suma de cuadrados. La corrección de Duan solo hace falta para expresar predicciones en pesos promedio. Los efectos que presento en el capítulo 3 son diferencias porcentuales y no la necesitan.

> **Implementación:** notebook 15, secciones 8 y 10 a 13.

## 2.8 El modelo final y cómo lo leo {#sec:modelofinal}

El modelo final, M5, es:

$$\ln(1+y_i) = \beta_0 + f(\text{edad}_i) + g(\text{horas}_i) + \text{esc}_i'\gamma + \text{trab}_i'\delta + \text{hog}_i'\eta + \text{terr}_i'\theta + \text{inter}_i'\phi + u_i,$$

donde:

- $f$ es el polinomio cuadrático de la edad centrada en 40 años;
- $g$ es el *spline* de horas con nudos en 20, 40, 48 y 60;
- $\text{esc}_i$ contiene el nivel educativo homologado y los grados respecto a la conclusión del nivel;
- $\text{trab}_i$ contiene la subordinación, el contrato, la seguridad social, el tamaño de la empresa, el indicador de dos o más trabajos, la ocupación y el sector;
- $\text{hog}_i$ contiene el parentesco, el estado conyugal, la lengua indígena, la autoadscripción, el alfabetismo, el estrato socioeconómico y la composición del hogar;
- $\text{terr}_i$ contiene la región y el tamaño de localidad;
- $\text{inter}_i$ contiene los cinco bloques de interacciones de la sección 2.5.5.

Lo estimo por separado en cada año, con errores agrupados por hogar. Lo acompañan dos modelos:

- **M3**, sin ocupación ni sector, para la asociación total de la escolaridad;
- **M5 con entidad**, para los efectos estatales.

**Por qué no basta con leer los coeficientes.** Con interacciones, el coeficiente de una variable describe solo a las personas de las categorías de referencia. Por ejemplo, en M5 el coeficiente de *Mujer* es la brecha para una persona de 40 años, soltera, sin menores en el hogar, de la región Centro y de una localidad de 100 mil habitantes o más. Para describir a toda la población uso el **efecto promedio contrafactual**:

$$\text{EP}(c) = \frac1n\sum_{i=1}^n \big[x_i(c) - x_i(r)\big]'\hat\beta.$$

Para cada persona $i$ comparo su predicción con la característica evaluada, $c$, y con la de referencia, $r$, manteniendo todo lo demás como se observó, y promedio la diferencia. Como el efecto es una combinación lineal de los coeficientes, su varianza se calcula de forma exacta con la matriz de covarianza agrupada por hogar. Lo reporto como $100[\exp(\text{EP}) - 1]$, la diferencia porcentual en la media geométrica de $1+$ingreso. Por ser una diferencia en la media geométrica, no requiere la corrección de Duan.

**Un contraste corregido al interpretar.** Al calcular el efecto de ser asalariado cambiando solo la subordinación, el modelo producía combinaciones imposibles, como un independiente con contrato. Lo redefiní como un contraste conjunto de **inserción laboral**, que compara tres situaciones:

- trabajo independiente, la referencia;
- trabajo subordinado sin contrato;
- trabajo subordinado con contrato.

**Cambios entre 2018 y 2024.** Las muestras de cada año son independientes, así que contrasto el cambio de un efecto con

$$z = \frac{\widehat{\text{EP}}_{2024} - \widehat{\text{EP}}_{2018}}{\sqrt{\widehat{\text{se}}^2_{2024} + \widehat{\text{se}}^2_{2018}}},$$

y su estabilidad en los cuatro años con una prueba $\chi^2$ con tres grados de libertad. Como pruebo muchos contrastes a la vez, ajusté los valores $p$ con el método de @holm1979, que controla la probabilidad de cometer al menos un error en cada familia de contrastes.

> **Implementación:** estimación y lectura del modelo final en el notebook 16 (`16_interpretacion_modelo_final`), secciones 2 a 8.

## 2.9 Esfuerzo de cómputo {#sec:computo}

Los notebooks se ejecutaron en una computadora con las siguientes características:

- **Procesador:** AMD Ryzen Threadripper 1950X, con 16 núcleos y 32 hilos.
- **Memoria:** 32 GB de RAM.
- **Sistema operativo:** Windows 10.
- **Software:** Python 3.11.3, con pandas 3.0.6, NumPy 2.4.6, statsmodels 0.15.0, SciPy 1.17.1 y scikit-learn 1.9.1.

El Cuadro 2.10 muestra el tiempo de la última ejecución completa de cada notebook. Lo tomé de los registros de ejecución que el propio notebook guarda en cada celda.

| Notebook | Qué hace | Tiempo | Parte más costosa |
| --- | --- | ---: | --- |
| 05 | Construye las bases de personas y de hogares | 4.0 min | Base de personas (2.5 min) |
| 12 | Prepara la base de un año | 1.1 min por año | — |
| 13 | Diagnóstico de 2024 | Sin registro | — |
| 14 | Comparación temporal | 11.7 min | Efectos en pesos con 500 simulaciones (9.2 min) |
| 15 | Especificación y validación | 30.0 min | Huber (9.8 min), regresión cuantílica (6.8 min) e interacciones (4.1 min) |
| 16 | Interpretación y robustez | 84.2 min | Huber y cuantílica sobre M5 (29.9 min), perfiles de edad (14.2 min) y Box–Cox (9.4 min) |
| **Total** | | **2.2 h** | |

: Tiempo de ejecución de los notebooks de modelado. Fuente: elaboración propia con los registros de ejecución de cada notebook. {#tbl:computo}

El total suma el notebook 12 una vez por año. Tres tipos de cálculo concentran la mayor parte del tiempo:

- **Estimadores iterativos:** Huber se resuelve por mínimos cuadrados reponderados y la regresión cuantílica por programación lineal. Ambos repiten operaciones sobre matrices de unas 140 mil filas por 115 columnas, para cada año y cada cuantil.
- **Escenarios contrafactuales:** los efectos promedio, y sobre todo los perfiles de edad, requieren construir una matriz completa por cada escenario evaluado.
- **Simulaciones:** los intervalos de los efectos en pesos del notebook 14 se obtienen simulando 500 veces los coeficientes.

La validación cruzada, en cambio, es rápida: el notebook 15 evita recalcular la matriz completa en cada pliegue. Al cierre del trabajo volveré a ejecutar la cadena completa, del notebook 05 al 16, como prueba de reproducibilidad, y actualizaré este cuadro.

## 2.10 Síntesis del capítulo

El modelo final resultó de tres etapas, cada una construida sobre lo que mostró la anterior:

- **El diagnóstico de 2024** estableció la escala logarítmica, los errores agrupados por hogar y la necesidad de revisar la forma funcional.
- **El modelo común** mostró que los coeficientes cambian entre años, así que el modelo se estima por año.
- **La escalera de especificaciones** subió el ajuste fuera de muestra de 0.43–0.45 a 0.52–0.55 sin sobreajustar. La mayor mejora vino de la forma funcional.

Las decisiones que condicionan la lectura de los resultados son cinco:

- la escolaridad se lee en M3 y el resto de los determinantes en M5;
- las interacciones entraron por una regla fijada antes de ver los resultados y cumplida en los cuatro años;
- la inferencia usa errores agrupados por hogar;
- el modelo se interpreta con efectos promedio contrafactuales;
- los cambios entre años se contrastan con corrección por comparaciones múltiples.

Los supuestos que fallan, la varianza constante y la normalidad, afectan la precisión y no los coeficientes. Los atendí con errores robustos y con estimadores alternativos que en el capítulo 3 sirven como pruebas de robustez.

<!--
Notas para revisión (se eliminan en la versión final):
1. La Figura 2.1 combina dos imágenes del notebook 13 (pesos y logaritmo); en el Markdown solo se enlaza la primera, y el LaTeX muestra ambas. El notebook 17 las copia como PNG porque sus datos no se exportaron como tabla.
2. El Cuadro 2.10 se actualizará con la corrida de referencia (notebooks 05 a 16 con tiempos).
3. Verificar en el notebook 13 si conviene citar la cifra exacta de importancia del árbol o dejar la lectura cualitativa.
4. Las referencias nuevas (Goldin, Blau y Kahn, Glaeser y Maré, Cleveland, Efron y Morris, Manning, MacKinnon y White, Seabold y Perktold, Pedregosa et al.) se verifican en la auditoría final.
-->
