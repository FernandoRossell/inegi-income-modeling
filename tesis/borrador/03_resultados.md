# 3. Resultados {#sec:resultados}

En este capítulo presento lo que el modelo final dice sobre los determinantes del ingreso laboral: qué características se asocian con un ingreso mayor o menor, cómo difieren esas asociaciones en el territorio y cómo cambiaron entre 2018 y 2024. Organizo los resultados alrededor de las cuatro hipótesis de la tesina:

- la escolaridad (H1), en la sección 3.3;
- la brecha de género (H2), en la sección 3.5;
- el territorio (H3), en la sección 3.8;
- los cambios entre levantamientos (H4), en la sección 3.9.

Entre ellas describo el ciclo de vida, las características del trabajo y las del hogar. Cierro con las pruebas de robustez, que muestran qué resultados dependen del estimador, de la escala o de la ponderación.

Todas las cifras provienen de la ejecución completa del notebook 16 del 1 de noviembre de 2026, con los cuatro levantamientos y sin submuestras. El notebook vuelve a estimar los modelos a partir de las bases que exporta el notebook 15; no reutiliza coeficientes guardados.

## 3.1 Cómo leer los resultados {#sec:lectura}

**Los modelos.** Uso los tres modelos de la sección 2.8, estimados por separado en cada año con errores agrupados por hogar:

- **M5**, el modelo final, para todos los determinantes salvo la asociación total de la escolaridad;
- **M3**, sin ocupación ni sector, para la asociación total de la escolaridad;
- **M5 con entidad**, para los efectos de las entidades federativas.

**La medida.** Cada resultado es un efecto promedio contrafactual (sección 2.8), expresado como diferencia porcentual. Por ejemplo, el efecto de ser mujer en 2024, −28.0%, se lee así: si todas las personas de la muestra fueran mujeres, con sus mismas características, ocupación, sector y lugar de residencia, su ingreso típico sería 28.0% menor que si todas fueran hombres. El ingreso típico es la media geométrica de $1+$ingreso, no el ingreso promedio. Cada cuadro indica la categoría de referencia de cada variable. Las variables del trabajo principal se evalúan solo entre quienes lo tienen.

**Los cambios.** Expreso los cambios entre 2018 y 2024 en puntos porcentuales (pp) y los contrasto con la prueba $z$ de la sección 2.8. Al probar decenas de contrastes, algunos resultarían significativos por azar. Para evitarlo, ajusté los valores $p$ con el método de Holm dentro de cada familia de contrastes. La familia principal son los 61 efectos del modelo final, reunidos en los Cuadros 3.1, 3.2 y 3.4. Como las diferencias porcentuales no dependen del nivel de precios (sección 1.4.4), los cambios no requieren deflactar.

**Cuatro precauciones:**

1. **Son asociaciones, no efectos causales.** El modelo compara personas con las mismas características observadas, pero no descarta diferencias no observadas, como la habilidad, la calidad de la escuela o las redes.
2. **Describen la muestra.** Los promedios se calculan sobre las personas de la muestra de cada año, sin factores de expansión. En la sección 3.10.4 muestro que ponderar casi no cambia los efectos, salvo la magnitud de la brecha de género.
3. **No ajustan por costo de vida.** Los ingresos son nominales y no se corrigen por diferencias de precios entre regiones o tamaños de localidad. Parte de una brecha territorial puede reflejar el costo de vida.
4. **2020 es atípico.** Ese levantamiento se hizo durante la pandemia de COVID-19. Sus valores extremos en contrato, inserción laboral y localidades rurales pueden reflejar quién conservó su ingreso más que un cambio en los determinantes. Por eso el contraste principal es entre 2018 y 2024.

**Una interpretación revisada.** La primera versión de esta interpretación reportaba los efectos del modelo final sin contrastarlos. Al revisarla encontré cuatro problemas:

- **Sin robustez:** la brecha de género, el efecto más sensible a la cola baja de la distribución en el notebook 15, no tenía ninguna prueba de robustez.
- **Una lectura engañosa:** el mapa de calor de la brecha de género por región y tamaño de localidad sugería 16 estimaciones independientes, pero las 16 celdas salen de solo 7 parámetros del modelo.
- **Muestra frente a población:** el texto describía los promedios como de la población, aunque se calculaban sobre la muestra sin ponderar.
- **Una pregunta incompleta:** M5 compara personas con el mismo tipo de trabajo, así que no mide toda la desigualdad entre regiones.

Para corregirlos agregué tres cosas:

- una sección de robustez con reglas de lectura fijadas antes de ejecutarla (sección 3.10);
- la brecha de género por región y por tamaño de localidad, en lugar de por celda (sección 3.5);
- las capas de la brecha territorial (sección 3.8.2).

> **Implementación:** notebook 16, secciones 1 a 3; plan de la revisión en `notebooks/siguientes_pasos.md`.

## 3.2 Panorama de los determinantes {#sec:panorama}

El Cuadro 3.1 reúne los efectos promedio del modelo final, salvo dos grupos: los de escolaridad, que presento en el Cuadro 3.2 junto con los de M3, y los de ocupación, sector y tamaño de la empresa, que están en el Cuadro 3.4.

| | 2018 | 2020 | 2022 | 2024 | Cambio (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| *Persona (ref.: hombre; no habla lengua indígena; no se autoadscribe; sabe leer y escribir)* | | | | | |
| Mujer | −31.1 | −28.9 | −29.1 | −28.0 | 3.1* |
| Habla lengua indígena | −14.2 | −19.3 | −14.1 | −16.5 | −2.3 |
| Se autoadscribe indígena | −4.2 | −3.5 | −4.1 | −4.9 | −0.7 |
| No sabe leer ni escribir | −12.8 | −14.6 | −16.1 | −18.5 | −5.7 |
| *Trabajo (ref.: independiente; sin seguridad social; sin contrato; un trabajo)* | | | | | |
| Subordinado sin contrato | 3.7 | 10.1 | 2.9 | 3.6 | −0.2 |
| Subordinado con contrato | 22.3 | 37.8 | 20.1 | 21.7 | −0.6 |
| Con seguridad social | 16.0 | 16.1 | 15.0 | 16.2 | 0.2 |
| Con contrato escrito (entre subordinados) | 17.9 | 25.2 | 16.7 | 17.5 | −0.4 |
| Dos o más trabajos | 1.8† | −1.1† | 3.5 | 4.2 | 2.4 |
| *Hogar y zona (ref.: soltero(a); jefe(a) del hogar; estrato bajo; composición observada del hogar)* | | | | | |
| Casado(a) | 6.8 | 7.7 | 7.3 | 5.6 | −1.2 |
| Unión libre | 4.9 | 6.3 | 5.6 | 4.0 | −0.9 |
| Separado(a) o divorciado(a) | 7.8 | 5.7 | 6.7 | 6.7 | −1.1 |
| Viudo(a) | 6.6 | 2.8† | 3.7† | 5.2 | −1.4 |
| Cónyuge o pareja | −8.8 | −10.8 | −9.4 | −8.3 | 0.5 |
| Hijo(a) | −13.8 | −13.4 | −15.9 | −15.8 | −2.0 |
| Otro pariente | −14.2 | −14.6 | −14.5 | −12.9 | 1.3 |
| Sin parentesco o trabajo doméstico | −4.7† | −11.1 | −11.3 | −5.8 | −1.1 |
| Estrato medio bajo | 15.6 | 10.8 | 13.1 | 7.2 | −8.4* |
| Estrato medio alto | 21.3 | 15.9 | 18.8 | 9.2 | −12.1* |
| Estrato alto | 40.8 | 34.4 | 34.9 | 29.0 | −11.8* |
| Un menor de edad más en el hogar | −1.0 | 0.0† | −0.9 | −1.5 | −0.4 |
| Un integrante más en el hogar | 0.2† | −0.5 | 0.2† | −0.1† | −0.2 |
| Una persona adicional de 65 años o más | −2.6 | −0.8† | −2.1 | −2.8 | −0.2 |
| *Territorio (ref.: región Centro; 100,000 habitantes o más)* | | | | | |
| Centro Norte | 4.7 | 14.5 | 11.7 | 9.6 | 4.9* |
| Norte | 9.7 | 22.8 | 23.6 | 20.3 | 10.7* |
| Sur | −14.9 | −12.2 | −8.0 | −8.2 | 6.7* |
| 15,000 a 99,999 habitantes | −2.8 | 0.9† | −0.6† | −3.0 | −0.2 |
| 2,500 a 14,999 habitantes | −2.7 | 2.6 | −1.0† | −4.5 | −1.8 |
| Menos de 2,500 habitantes | −2.3 | 6.2 | 0.7† | −5.8 | −3.5* |
| Personas | 120,054 | 139,394 | 141,514 | 141,578 | |
| $R^2$ | 0.546 | 0.519 | 0.525 | 0.537 | |

: Efectos promedio del modelo final (M5): diferencia porcentual en la media geométrica de $1+$ingreso frente a la categoría de referencia. Cambio: diferencia 2018–2024 en puntos porcentuales. † El intervalo de confianza de 95% incluye el cero. * Cambio significativo al 5% con la corrección de Holm sobre los 61 efectos. Escolaridad en el Cuadro 3.2; ocupación, sector y tamaño de la empresa en el Cuadro 3.4. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:efectos}

Destacan tres rasgos generales:

- **Casi todos los efectos son distintos de cero.** De los 244 efectos estimados (61 por año), 224 tienen un intervalo de confianza de 95% que excluye el cero. Con 120 mil a 142 mil personas por año, la pregunta relevante no es si una asociación existe, sino qué tan grande es y si cambió.
- **Las magnitudes son muy desiguales.** Las asociaciones más grandes, de 20% a casi 100%, son las del posgrado, la ocupación directiva, el sexo, el tamaño de la empresa y el tipo de inserción laboral. En cambio, el número de integrantes del hogar y la diferencia entre Primaria y Secundaria concluidas dentro de la misma ocupación apenas importan: menos de 1% y de −0.7% a 2.2%, respectivamente.
- **El modelo explica algo más de la mitad de la variación.** Con un $R^2$ de 0.52 a 0.55, casi la mitad de las diferencias de ingreso entre personas se debe a factores que la ENIGH no observa.

Las secciones siguientes recorren cada grupo de determinantes.

> **Implementación:** notebook 16, sección 3.

## 3.3 Escolaridad {#sec:escolaridad}

La primera hipótesis plantea que la escolaridad se asocia positivamente con el ingreso laboral. La leo en M3, el modelo sin ocupación ni sector, porque la ocupación es en parte resultado de la escolaridad (sección 2.5.4). El Cuadro 3.2 presenta la prima de cada nivel concluido frente a Secundaria concluida en M3 y en M5, y la Figura 3.1 la muestra con sus intervalos de confianza.

| | 2018 | 2020 | 2022 | 2024 | Cambio (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| *Asociación total (M3)* | | | | | |
| Sin escolaridad o inicial | −17.7 | −8.8 | −13.3 | −11.5 | 6.2 |
| Primaria | −4.1 | −1.7 | −3.5 | −5.3 | −1.3 |
| Media superior | 14.4 | 12.5 | 12.0 | 11.2 | −3.2* |
| Técnica o comercial | 22.2 | 19.8 | 20.6 | 12.6 | −9.6* |
| Normal | 72.3 | 79.5 | 66.2 | 52.2 | −20.2 |
| Licenciatura o profesional | 64.7 | 56.5 | 52.7 | 43.4 | −21.2* |
| Posgrado | 171.9 | 163.7 | 150.3 | 110.0 | −61.9* |
| *Dentro de la ocupación y el sector (M5)* | | | | | |
| Sin escolaridad o inicial | −6.7 | 7.7 | 0.9† | 1.6† | 8.3 |
| Primaria | 0.3† | 2.2 | 0.1† | −0.7† | −1.1 |
| Media superior | 9.2 | 6.8 | 6.5 | 7.2 | −2.0 |
| Técnica o comercial | 10.5 | 6.3 | 9.8 | 5.1 | −5.4 |
| Normal | 33.3 | 37.9 | 39.5 | 29.3 | −4.0 |
| Licenciatura o profesional | 41.8 | 33.2 | 33.8 | 28.9 | −12.9* |
| Posgrado | 97.7 | 89.3 | 89.6 | 68.0 | −29.8* |
| Un grado más dentro del nivel | 2.9 | 2.4 | 2.6 | 2.7 | −0.1 |

: Prima de cada nivel concluido frente a Secundaria concluida: asociación total (M3, sin ocupación ni sector) y dentro de la ocupación y el sector (M5). † El intervalo de confianza de 95% incluye el cero. * Cambio significativo al 5% con la corrección de Holm: sobre los 7 niveles en M3 y sobre los 61 efectos en M5. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:escolaridad}

![Prima de cada nivel educativo concluido frente a Secundaria concluida: asociación total (M3) y dentro de la ocupación y el sector (M5), por año, con intervalos de confianza de 95%. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/prima_educativa_m3_m5.png){#fig:prima}

**Un gradiente claro.** La prima crece con el nivel educativo en los cuatro años:

- quien concluyó la Primaria tiene un ingreso entre 1.7% y 5.3% menor que quien concluyó la Secundaria, y quien no tiene escolaridad, entre 8.8% y 17.7% menor;
- la Media superior se asocia con un ingreso de 11.2% a 14.4% mayor, y la educación Técnica o comercial, con uno de 12.6% a 22.2% mayor;
- la Licenciatura se asocia con un ingreso de 43.4% a 64.7% mayor, y el Posgrado, con uno de 110.0% a 171.9% mayor: más del doble que con Secundaria;
- la Normal tiene primas altas, de 52.2% a 79.5%, pero con intervalos amplios por su menor número de observaciones.

Además, en M5, cada grado aprobado dentro del nivel se asocia con un ingreso de 2.4% a 2.9% mayor. La hipótesis H1 se sostiene en los cuatro levantamientos.

**Cuánto opera a través de la ocupación.** Dentro de la misma ocupación y sector (M5), las primas son menores: de 28.9% a 41.8% para la Licenciatura y de 68.0% a 97.7% para el Posgrado. En escala logarítmica, la prima de M5 conserva cerca de 70% de la de M3 en ambos niveles, tanto en 2018 como en 2024. Es decir, alrededor de 30% de la asociación de la educación superior con el ingreso pasa por el tipo de ocupación y de sector al que da acceso. El resto se observa entre personas con el mismo tipo de trabajo.

**La prima es mayor en la parte alta de la distribución.** La regresión cuantílica (sección 3.10.2) muestra que en 2024 la prima de la Licenciatura en M5 es de 15.2% en el cuantil 0.1 de la distribución condicional, de 26.7% en la mediana y de 41.2% en el cuantil 0.9. La del Posgrado pasa de 50.6% a 87.7% entre esos mismos cuantiles (Cuadro 3.7). La escolaridad no solo se asocia con un ingreso típico mayor, sino también con una mayor dispersión del ingreso.

**Las primas cayeron.** La prima de la educación superior se redujo de manera sostenida entre 2018 y 2024. En M3, la de la Licenciatura bajó de 64.7% a 43.4% (−21.2 pp) y la del Posgrado, de 171.9% a 110.0% (−61.9 pp). También bajaron las de la Media superior (−3.2 pp) y la educación Técnica o comercial (−9.6 pp). La caída de las primas de Licenciatura y Posgrado:

- es significativa también dentro de la ocupación (M5: −12.9 y −29.8 pp);
- aparece en los tres cuantiles estimados y en la escala de Box–Cox (sección 3.10);
- se observa entre subordinados y entre independientes, aunque solo es significativa entre los primeros (Cuadro 3.8).

Es uno de los resultados más robustos del capítulo. En la sección 3.9 lo relaciono con la caída de las primas de las ocupaciones mejor pagadas.

> **Implementación:** notebook 16, sección 4.

## 3.4 Ciclo de vida y horas trabajadas {#sec:ciclo}

Para describir el perfil de edad fijé la edad de todas las personas en cada valor de una rejilla, de 18 a 80 años cada dos años, y promedié las predicciones del modelo final. Hice lo mismo fijando además el sexo o el nivel educativo. Expreso el resultado frente a un perfil de referencia de cada año: los hombres de 40 años, o las personas con Secundaria a los 40 años. Así comparo la forma de los perfiles entre años, no su nivel nominal (Figura 3.2).

![Perfiles de ingreso por edad según el modelo final: por sexo, frente a los hombres de 40 años (panel superior), y por nivel educativo, frente a Secundaria a los 40 años (panel inferior), con intervalos de confianza de 95%. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/perfiles_edad.png){#fig:edad}

**Un perfil cóncavo y estable.** El ingreso sube con la edad hasta los 40 a 44 años y baja después, como predice la ecuación de Mincer. Entre los hombres, el ingreso es menor que a los 40 años en:

- 20.6% a 24.2% a los 18 años;
- 14.0% a 17.1% a los 60 años;
- 30.0% a 35.4% a los 70 años.

La forma del perfil es casi idéntica en los cuatro años. El de las mujeres tiene la misma forma, pero es más bajo; analizo la brecha entre ambos en la sección 3.5.

**Más escolaridad, perfiles más empinados.** El panel inferior de la Figura 3.2 muestra que el ingreso alcanza su máximo más tarde cuanto mayor es la escolaridad:

- alrededor de los 36 años con Primaria y de los 38 con Secundaria;
- de los 42 a 44 con Media superior;
- de los 46 a 48 con Licenciatura;
- después de los 50 con Posgrado.

Por eso la prima educativa crece en la primera parte de la vida laboral. En 2024, a la misma edad, el ingreso con Licenciatura es 19.8% mayor que con Secundaria a los 30 años y 50.0% mayor a los 50 años. Es el patrón que documentan @heckman2006: los perfiles de ingreso no son paralelos entre niveles educativos, como supone la ecuación de Mincer original. Los extremos de la rejilla tienen poco soporte en los datos, porque casi nadie concluye una licenciatura a los 18 años, y el perfil del posgrado tiene intervalos amplios en las edades avanzadas.

**Horas trabajadas.** El *spline* de horas interactúa con la subordinación, así que construí el perfil dentro de cada grupo. Fijé las horas de cada persona con trabajo principal en una rejilla de 5 a 80 horas semanales y comparé con 40 horas (Figura 3.3).

![Diferencia porcentual del ingreso frente a 40 horas semanales, por tipo de inserción laboral y año. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/perfil_horas.png){#fig:horas}

Los perfiles se parecen por debajo de 40 horas y se separan por encima:

- **Menos de 40 horas:** con 20 horas, el ingreso es 31.6% a 33.6% menor entre los subordinados y 35.6% a 40.9% menor entre los independientes.
- **Subordinados, más de 40 horas:** el ingreso apenas crece. Es 3.4% a 5.1% mayor con 50 horas y 10.1% a 12.1% mayor con 60; después se estanca, con 12.3% a 13.0% más a las 80 horas.
- **Independientes, más de 40 horas:** el ingreso sigue creciendo. Es 15.8% a 20.2% mayor con 50 horas, 30.7% a 46.4% mayor con 60 y 46.2% a 57.1% mayor con 80.

Una lectura posible es que el ingreso de un asalariado depende sobre todo del salario pactado, y las horas por encima de la jornada completa se reflejan poco en él. Para un independiente, en cambio, más horas suelen significar más ventas o más producción. La forma de ambos perfiles es estable entre años, lo que coincide con la prueba de Wald del notebook 14: el coeficiente de las horas fue el único que no cambió entre levantamientos (sección 2.4).

> **Implementación:** notebook 16, secciones 5 y 6.

## 3.5 Brecha de género {#sec:genero}

La segunda hipótesis plantea que existen diferencias de ingreso por género aun después de controlar por características observables. El Cuadro 3.3 resume la brecha total, por territorio y por inserción laboral.

| | 2018 | 2020 | 2022 | 2024 | Cambio (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Todas las personas (M5) | −31.1 | −28.9 | −29.1 | −28.0 | 3.1* |
| *Por región* | | | | | |
| Centro | −28.9 | −28.8 | −26.8 | −24.8 | 4.1* |
| Centro Norte | −32.3 | −28.7 | −30.0 | −29.1 | 3.3* |
| Norte | −31.0 | −29.1 | −27.9 | −25.6 | 5.4* |
| Sur | −32.1 | −29.2 | −31.6 | −32.4 | −0.3 |
| *Por tamaño de localidad* | | | | | |
| 100,000 habitantes o más | −24.5 | −23.8 | −22.7 | −21.8 | 2.8* |
| 15,000 a 99,999 habitantes | −29.3 | −27.3 | −26.5 | −23.8 | 5.4* |
| 2,500 a 14,999 habitantes | −31.8 | −29.8 | −31.1 | −28.2 | 3.6* |
| Menos de 2,500 habitantes | −37.5 | −33.8 | −35.1 | −35.0 | 2.5* |
| *Por inserción laboral (ecuaciones separadas)* | | | | | |
| Subordinados | −23.9 | −22.9 | −22.5 | −21.1 | 2.8* |
| Independientes | −49.8 | −46.2 | −45.6 | −45.9 | 3.8 |

: Brecha de género: diferencia porcentual del ingreso de las mujeres frente al de los hombres con las mismas características, en total, por territorio y por inserción laboral. * Cambio 2018–2024 significativo al 5% con la corrección de Holm: sobre los 61 efectos en el total, sobre las 8 categorías territoriales y sobre los efectos de cada grupo en las ecuaciones separadas. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:genero}

**La brecha persiste con todos los controles.** Una mujer con la misma escolaridad, edad, estado conyugal, ocupación, sector, horas de trabajo, inserción laboral y lugar de residencia que un hombre tiene un ingreso típico 28.0% a 31.1% menor. La hipótesis H2 se sostiene en los cuatro levantamientos. La brecha se redujo 3.1 pp entre 2018 y 2024, un cambio significativo tras la corrección de Holm, pero sigue siendo una de las asociaciones más grandes del modelo.

**Cambia a lo largo de la vida.** Por la interacción del sexo con la edad, la brecha no es constante (Figura 3.2):

- es mayor entre los más jóvenes: de 33.0% a 36.7% a los 18 años;
- se reduce hasta su mínimo, de 25.2% a 28.6%, entre los 46 y los 56 años;
- vuelve a ampliarse después de los 60 años.

Estos perfiles conservan el estado conyugal y el número de menores de cada persona como se observaron. Describen, por lo tanto, cómo cambia la brecha con la edad, no el efecto del matrimonio o de la crianza.

**Es mayor cuanto más pequeña es la localidad.** En 2024 la brecha va de 21.8% en las localidades de 100 mil habitantes o más a 35.0% en las de menos de 2,500. Por región, va de 24.8% en el Centro a 32.4% en el Sur.

**Se redujo en todas partes, salvo en el Sur.** Entre 2018 y 2024, la brecha se redujo entre 2.5 y 5.4 pp en los cuatro tamaños de localidad y en tres de las cuatro regiones. En el Sur no cambió: fue de 32.1% en 2018 y de 32.4% en 2024.

**Por qué la presento por región y por localidad, y no por celda.** El modelo incluye las interacciones del sexo con la región y con el tamaño de localidad, pero no la interacción triple. En logaritmos, la brecha de cada combinación de región y localidad es la suma de una base, un desplazamiento por región y otro por localidad. Las 16 combinaciones provienen de 7 parámetros y no son estimaciones independientes. Presentarlas como 16 brechas, y probar 16 cambios, exageraría la información disponible. Por eso reporto las dos dimensiones por separado, con una familia de 8 contrastes de cambio.

**Es muy distinta entre asalariados e independientes.** Al estimar el modelo por separado (sección 3.10.1), la brecha es de 21.1% a 23.9% entre los subordinados y de 45.6% a 49.8% entre los independientes. La brecha conjunta, de 28% a 31%, promedia dos realidades muy distintas. Entre los subordinados se redujo 2.8 pp, un cambio significativo; entre los independientes, la reducción de 3.8 pp no lo es.

**Su magnitud depende del estimador; su reducción no.** La brecha de género es el efecto más sensible a la forma de estimarlo (Cuadro 3.7). En 2024 es de:

- 28.0% con MCO;
- 23.4% con el estimador de Huber;
- 32.0% en el cuantil 0.1, 21.2% en la mediana y 20.2% en el cuantil 0.9;
- 24.9% con medias ponderadas por el factor de expansión.

Es mayor en la parte baja de la distribución, y su magnitud debe leerse como un rango de 21% a 28% según el estimador. La reducción entre 2018 y 2024, en cambio, es muy parecida con todos: 3.1 pp con MCO, 3.2 con Huber, 3.4 con la mediana y 2.7 en la escala de Box–Cox (Cuadro 3.6).

> **Implementación:** notebook 16, secciones 3, 5, 7.1, 8.1 y 9.

## 3.6 Inserción laboral y características del trabajo {#sec:trabajo}

**Inserción laboral.** Como expliqué en la sección 2.8, la subordinación y el contrato se interpretan juntos, con el trabajo independiente como referencia (Cuadro 3.1):

- **Subordinado con contrato:** tiene un ingreso típico 20.1% a 22.3% mayor que el de un independiente con las mismas características en 2018, 2022 y 2024, y 37.8% mayor en 2020.
- **Subordinado sin contrato:** la diferencia es pequeña, de 2.9% a 3.7% (10.1% en 2020), y no resiste el cambio de escala. En Box–Cox cambia de signo (−5.3% en 2024; sección 3.10.3), así que no la interpreto.

Los promedios esconden distribuciones muy distintas (Cuadro 3.7). En el cuantil 0.1, el trabajo subordinado con contrato tiene un ingreso 143% a 184% mayor que el independiente; en el cuantil 0.9, 21% a 29% menor. El empleo asalariado con contrato protege la parte baja de la distribución, mientras que los ingresos más altos se concentran entre los independientes.

**Seguridad social y contrato.** Tener seguridad social se asocia con un ingreso de 15.0% a 16.2% mayor, sin cambio entre 2018 y 2024 (0.2 pp). Entre los subordinados, el contrato escrito se asocia con un ingreso de 16.7% a 17.9% mayor, salvo en 2020 (25.2%). Su cambio entre 2018 y 2024 no es significativo, aunque la prueba de estabilidad en los cuatro años rechaza por el valor de 2020. Ambas primas:

- **son mayores en la parte baja de la distribución:** la de la seguridad social es de 25.4% a 27.3% en el cuantil 0.1 y de 8.7% a 11.4% en el cuantil 0.9; la del contrato, de 26.6% a 40.0% y de 11.2% a 16.3%, respectivamente;
- **dependen del tipo de inserción:** la seguridad social se asocia con 17.2% a 18.1% más ingreso entre los subordinados, pero solo con 1.0% a 5.3% más entre los independientes (Cuadro 3.8).

**Tamaño de la empresa.** El ingreso crece con el tamaño de la empresa (Cuadro 3.4). Frente a las de 2 a 5 personas:

- trabajar solo, en una unidad de una persona, se asocia con 25.8% a 28.9% menos ingreso;
- las empresas de 6 a 50 personas, con 12.2% a 17.3% más;
- las de 51 a 250, con 20.3% a 22.1% más;
- las de 251 o más, con 27.2% a 30.5% más.

El gradiente es estable en el tiempo. La categoría *No sabe* aumentó de 4.1% a 11.4%, un cambio significativo, pero sin una lectura sustantiva.

| | 2018 | 2020 | 2022 | 2024 | Cambio (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| *Tamaño de la empresa (ref.: 2 a 5 personas)* | | | | | |
| 1 persona | −25.8 | −28.9 | −26.2 | −26.6 | −0.7 |
| 6 a 10 personas | 12.3 | 14.7 | 13.3 | 12.2 | −0.1 |
| 11 a 50 personas | 15.6 | 17.3 | 15.4 | 14.5 | −1.0 |
| 51 a 250 personas | 20.8 | 22.1 | 20.5 | 20.3 | −0.6 |
| 251 personas o más | 28.6 | 30.5 | 27.9 | 27.2 | −1.4 |
| No sabe | 4.1 | 5.6 | 8.9 | 11.4 | 7.3* |
| *División ocupacional (ref.: actividades elementales y de apoyo)* | | | | | |
| Funcionarios, directores y jefes | 76.4 | 79.2 | 70.8 | 62.4 | −14.0* |
| Profesionistas y técnicos | 34.7 | 32.2 | 34.1 | 27.6 | −7.1* |
| Auxiliares administrativos | 13.3 | 15.7 | 11.0 | 7.1 | −6.3* |
| Comerciantes y ventas | 11.5 | 10.8 | 10.8 | 8.8 | −2.7 |
| Servicios personales y vigilancia | 5.5 | 9.3 | 7.9 | 5.9 | 0.4 |
| Artesanales y construcción | 11.5 | 11.3 | 11.5 | 13.7 | 2.1 |
| Operadores y conductores | 10.1 | 7.3 | 9.0 | 10.1 | −0.1 |
| Agropecuarios | −21.2 | −15.4 | −21.8 | −26.0 | −4.8 |
| *Sector de actividad (ref.: comercio)* | | | | | |
| Minería y energía | 29.2 | 31.8 | 20.9 | 21.3 | −7.9 |
| Gobierno | 20.7 | 28.3 | 15.0 | 9.4 | −11.2* |
| Otros servicios | 23.0 | 16.2 | 20.7 | 19.6 | −3.5 |
| Transporte | 16.8 | 10.5 | 18.8 | 18.8 | 2.0 |
| Educación y salud | 17.6 | 25.3 | 13.5 | 10.0 | −7.6* |
| Alojamiento, alimentos y esparcimiento | 15.8 | 0.4† | 14.8 | 16.4 | 0.7 |
| Construcción | 13.1 | 5.5 | 14.9 | 16.3 | 3.2 |
| Servicios profesionales, financieros e información | 6.6 | 6.7 | 7.9 | 7.5 | 0.9 |
| Manufacturas | −4.9 | −5.5 | −2.7 | −3.4 | 1.5 |
| Agropecuario | −13.2 | −12.8 | −9.2 | −11.4 | 1.7 |

: Efectos promedio del tamaño de la empresa, la división ocupacional y el sector de actividad en el modelo final (M5), entre personas con trabajo principal. † El intervalo de confianza de 95% incluye el cero. * Cambio significativo al 5% con la corrección de Holm sobre los 61 efectos. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:trabajo}

**Ocupación.** Frente a las actividades elementales y de apoyo, el ingreso típico es mayor en casi todas las divisiones ocupacionales:

- funcionarios, directores y jefes: 62.4% a 79.2% mayor;
- profesionistas y técnicos: 27.6% a 34.7% mayor;
- el resto de las ocupaciones no agropecuarias: de 5.5% a 15.7% mayor;
- ocupaciones agropecuarias: 15.4% a 26.0% menor.

Las primas de las tres ocupaciones mejor pagadas cayeron de manera significativa entre 2018 y 2024: 14.0 pp la de funcionarios y directivos, 7.1 la de profesionistas y técnicos y 6.3 la de auxiliares administrativos.

**Sector.** Frente al comercio, los sectores con mayor ingreso son minería y energía (20.9% a 31.8% más), otros servicios (16.2% a 23.0%), gobierno (9.4% a 28.3%) y transporte (10.5% a 18.8%). Las manufacturas (2.7% a 5.5% menos) y el sector agropecuario (9.2% a 13.2% menos) están por debajo. Dos cambios destacan:

- **Sector público:** las primas del gobierno y de educación y salud cayeron 11.2 y 7.6 pp, respectivamente.
- **Pandemia:** en 2020, la prima de alojamiento, alimentos y esparcimiento casi desapareció (0.4%) y la de construcción bajó a 5.5%; ambas se recuperaron en 2022.

**Dos o más trabajos.** Tener más de un trabajo se asocia con una diferencia pequeña, de −1.1% a 4.2%, que no es significativa en 2018 ni en 2020.

> **Implementación:** notebook 16, secciones 3 y 9.3.

## 3.7 Características personales y del hogar {#sec:hogar}

**Lengua indígena y autoadscripción.** Hablar una lengua indígena se asocia con un ingreso 14.1% a 19.3% menor, con la misma escolaridad, ocupación y lugar de residencia. La autoadscripción indígena agrega una diferencia menor, de 3.5% a 4.9%. La brecha por lengua no cambió de manera significativa entre 2018 y 2024 (−2.3 pp). Es mucho mayor entre los independientes (20.7% a 24.8%) que entre los subordinados (5.8% a 11.3%).

**Alfabetismo.** Quien no sabe leer ni escribir tiene un ingreso 12.8% a 18.5% menor que quien sí sabe, con el mismo nivel educativo formal. La diferencia creció 5.7 pp, pero el cambio no es significativo tras la corrección de Holm.

**Estado conyugal y parentesco.** Las personas casadas, en unión libre, separadas o viudas tienen un ingreso 2.8% a 7.8% mayor que las solteras. Respecto a quien encabeza el hogar, el ingreso es menor en:

- 8.3% a 10.8% para el cónyuge o la pareja;
- 13.4% a 15.9% para los hijos e hijas;
- 12.9% a 14.6% para otros parientes.

Como la jefatura la declaran los propios integrantes del hogar, esta diferencia puede reflejar en parte que se reconoce como jefe o jefa a quien más aporta.

**Estrato socioeconómico.** El INEGI asigna el estrato a la unidad primaria de muestreo, el conjunto de viviendas donde vive la persona, con indicadores del censo sobre sus habitantes y sus viviendas [@inegi_diseno2024]. Es una característica de la zona, no del ingreso del hogar. Frente al estrato bajo, el ingreso típico es mayor en:

- 29.0% a 40.8% en las zonas de estrato alto;
- 9.2% a 21.3% en las de estrato medio alto;
- 7.2% a 15.6% en las de estrato medio bajo.

Las tres diferencias se redujeron entre 2018 y 2024, entre 8.4 y 12.1 pp.

**Composición del hogar.** Cada menor de edad adicional se asocia con hasta 1.5% menos ingreso, y cada persona adicional de 65 años o más, con 0.8% a 2.8% menos. El número total de integrantes no importa.

> **Implementación:** notebook 16, secciones 3 y 9.2.

## 3.8 Territorio {#sec:territorio}

La tercera hipótesis plantea que las características de la región de residencia ayudan a explicar el ingreso laboral. La analizo en tres niveles: las regiones y los tamaños de localidad, las capas de la brecha territorial y las entidades federativas. En los tres, los ingresos son nominales y no se ajustan por costo de vida.

### 3.8.1 Región y tamaño de localidad {#sec:region}

**Efectos principales.** Frente a la región Centro, y promediando sobre los tamaños de localidad (Cuadro 3.1):

- el Norte pasó de 9.7% más en 2018 a 20.3% más en 2024;
- el Centro Norte, de 4.7% a 9.6% más;
- el Sur, de 14.9% a 8.2% menos.

El tamaño de localidad, en cambio, importa poco en M5. Las localidades rurales tienen un ingreso de 2.3% a 5.8% menor que las de 100 mil habitantes o más, salvo en 2020 (6.2% mayor) y en 2022 (sin diferencia significativa). La razón es que M5 controla la ocupación y el sector, y gran parte de la desventaja rural pasa por ellos (sección 3.8.2).

**Región y localidad juntas.** La interacción región × localidad permite estimar cada combinación frente a las localidades de 100 mil habitantes o más del Centro (Figura 3.4).

![Diferencia porcentual del ingreso de cada combinación de región y tamaño de localidad frente a Centro con 100,000 habitantes o más, según el modelo final. Se indica el número de personas de cada celda y se marcan con "ns" las celdas cuyo intervalo de confianza de 95% incluye el cero. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/estratos_territoriales_anotado.png){#fig:estratos}

La figura muestra tres patrones:

- **La división norte–sur domina.** Desde 2020, todas las celdas del Norte y del Centro Norte están por encima de la referencia. Las del Sur están por debajo en los cuatro años.
- **La desventaja rural depende de la región.** En el Sur, la desventaja crece al pasar de las ciudades a las localidades pequeñas: en 2024 pasa de 5.3% a 6.0% menos en las ciudades a 21.0% menos en las localidades rurales. En el Norte ocurre lo contrario: entre personas con el mismo tipo de trabajo, las localidades rurales del Norte superan a las ciudades grandes del Centro en 13.4% a 33.8%.
- **Seis celdas cambiaron de manera significativa entre 2018 y 2024.** Cinco mejoraron frente a la referencia: las ciudades grandes del Norte (+9.7 pp) y del Centro Norte (+6.4), las localidades semiurbanas del Norte (+12.8), las urbanas medias del Sur (+11.8) y las rurales del Sur (+5.0). Las rurales del Centro empeoraron (−6.3 pp).

### 3.8.2 Capas de la brecha territorial {#sec:capas}

M5 compara personas con el mismo tipo de trabajo. Pero la desigualdad entre regiones también incluye que, por ejemplo, el Sur rural tiene otra estructura ocupacional. Para separar ambas partes comparo tres capas de la brecha de cada combinación frente a las ciudades grandes del Centro (Cuadro 3.5):

1. **Bruta:** la diferencia de medias de $\ln(1+y)$, sin controles.
2. **M3:** con las características individuales, laborales y del hogar, pero sin ocupación ni sector.
3. **M5:** el modelo final.

La diferencia entre la capa bruta y M3 es la parte asociada con las características de las personas, como la escolaridad, la edad o la inserción laboral. La diferencia entre M3 y M5 es la que pasa por la ocupación y el sector. M5 es la brecha que queda entre personas con el mismo tipo de trabajo.

| | 2018: bruta | 2018: M3 | 2018: M5 | 2024: bruta | 2024: M3 | 2024: M5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| *Centro* | | | | | | |
| 100,000 habitantes o más | ref. | ref. | ref. | ref. | ref. | ref. |
| 15,000 a 99,999 habitantes | −25.7 | −8.1 | −7.1 | −19.3 | −6.1 | −5.5 |
| 2,500 a 14,999 habitantes | −35.7 | −9.9 | −6.5 | −34.5 | −11.9 | −8.9 |
| Menos de 2,500 habitantes | −43.8 | −6.0 | −2.3† | −45.1 | −13.3 | −8.5 |
| *Centro Norte* | | | | | | |
| 100,000 habitantes o más | −0.8† | −3.1 | −2.2† | 6.5 | 3.3 | 4.3 |
| 15,000 a 99,999 habitantes | −12.6 | 2.7† | 4.6 | −14.3 | 1.0† | 3.6 |
| 2,500 a 14,999 habitantes | −22.4 | 3.3 | 7.5 | −22.9 | 2.3† | 6.6 |
| Menos de 2,500 habitantes | −41.7 | −6.5 | 3.1 | −40.6 | −7.3 | 3.4 |
| *Norte* | | | | | | |
| 100,000 habitantes o más | 12.0 | 3.8 | 5.3 | 23.7 | 14.2 | 15.0 |
| 15,000 a 99,999 habitantes | −4.2† | −0.2† | 2.6† | 0.8† | 5.8 | 7.2 |
| 2,500 a 14,999 habitantes | −22.2 | −7.2 | −2.4† | −8.9 | 7.1 | 10.4 |
| Menos de 2,500 habitantes | −29.2 | 4.2 | 13.4 | −24.1 | 5.6 | 17.2 |
| *Sur* | | | | | | |
| 100,000 habitantes o más | −15.0 | −5.8 | −7.8 | −10.9 | −4.5 | −6.0 |
| 15,000 a 99,999 habitantes | −41.7 | −16.4 | −17.2 | −29.0 | −4.8 | −5.3 |
| 2,500 a 14,999 habitantes | −56.8 | −18.0 | −16.2 | −48.0 | −15.6 | −14.0 |
| Menos de 2,500 habitantes | −74.7 | −33.2 | −26.1 | −67.6 | −28.7 | −21.0 |

: Capas de la brecha territorial: diferencia porcentual de cada combinación de región y tamaño de localidad frente a Centro con 100,000 habitantes o más, sin controles (bruta), con las características individuales, laborales y del hogar (M3) y con ocupación y sector (M5). † El intervalo de confianza de 95% incluye el cero. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:capas}

El Cuadro 3.5 muestra cuatro resultados:

- **Sur rural:** la brecha bruta es enorme: 74.7% menos en 2018 y 67.6% menos en 2024. Con M3 baja a 33.2% y 28.7%, y con M5 a 26.1% y 21.0%. En escala logarítmica, alrededor de 70% de la brecha bruta corresponde a diferencias en las características de las personas, de 7% a 9% a la ocupación y el sector, y cerca de una quinta parte persiste entre personas con el mismo tipo de trabajo.
- **El mismo patrón en las zonas rezagadas:** en las demás celdas del Sur y en las localidades rurales y semiurbanas del Centro, las brechas brutas son grandes y se explican sobre todo por las características de las personas.
- **Norte urbano:** la ventaja de las ciudades grandes del Norte, de 12.0% en 2018 y 23.7% en 2024, se mantiene con los controles: 5.3% y 15.0% en M5. En 2024, dos tercios de la ventaja en logaritmos persisten entre personas comparables, así que no es solo un efecto de composición.
- **Cambios de signo:** en 2024, las localidades rurales del Norte tienen una brecha bruta de 24.1% menos, pero una ventaja de 17.2% en M5; las del Centro Norte pasan de 40.6% menos a 3.4% más. Quienes viven ahí ganan menos en promedio por sus características. Frente a personas iguales en las ciudades grandes del Centro, en cambio, ganan más.

En suma, la mayor parte de la desigualdad bruta entre territorios se debe a quién vive en cada lugar: su escolaridad, su inserción laboral y sus demás características. Aun así, entre personas comparables persiste una brecha territorial: alrededor de 20% de desventaja en el Sur rural y 15% de ventaja en las ciudades grandes del Norte en 2024, en pesos nominales.

### 3.8.3 Entidades federativas {#sec:entidades}

Con la entidad federativa en lugar de la región (M5 con entidad), cada efecto compara a las personas de la muestra si vivieran en una entidad frente a si vivieran en la Ciudad de México (Figura 3.5).

![Efectos de las entidades federativas frente a la Ciudad de México en el modelo final con entidad, 2018 y 2024, con intervalos de confianza de 95%. Fuente: elaboración propia con datos de la ENIGH 2018 y 2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/efectos_estatales.png){#fig:entidades}

**El ordenamiento reproduce la división norte–sur.** En 2024, los ingresos más bajos están en Guerrero (27.5% menos), Chiapas (24.9%), Tlaxcala (21.0%) y Oaxaca (20.8%). Los más altos, en Baja California (39.4% más), Baja California Sur (27.1%), Colima (17.4%) y Chihuahua (16.0%). Hay matices: Tlaxcala, Puebla e Hidalgo, del Centro, y Zacatecas, del Centro Norte, están entre las entidades con menor ingreso, y Quintana Roo, del Sur, supera a la Ciudad de México en 2024 (5.8%). Como mostré en la sección 2.7, la contracción bayesiana empírica apenas modifica estos efectos: son precisos y no reflejan ruido muestral.

**Trece entidades cambiaron, todas en la misma dirección.** Entre 2018 y 2024, 13 de las 31 entidades cambiaron de manera significativa frente a la Ciudad de México, y todas mejoraron su posición. Los mayores cambios son los de Baja California (24.9 pp), Colima (20.9), Chihuahua (14.9) y Baja California Sur (14.8). También mejoraron Tamaulipas, Aguascalientes, Veracruz, Guerrero, Coahuila, Tabasco, Quintana Roo, Yucatán y Guanajuato, entre 7.8 y 13.1 pp. Ninguna se alejó. Como la comparación es relativa, no distingue si esas entidades mejoraron o si la Ciudad de México perdió posición. Coincide, en todo caso, con la pérdida relativa de la región Centro que describo en la sección 3.9.

> **Implementación:** notebook 16, secciones 7, 7.1 y 7.2.

## 3.9 Cambios entre 2018 y 2024 {#sec:cambios}

La cuarta hipótesis plantea que la importancia relativa de los determinantes del ingreso cambió entre los levantamientos. De los 61 efectos del modelo final, 16 cambiaron de manera significativa entre 2018 y 2024 tras la corrección de Holm (Cuadro 3.6). Los 16 conservan la dirección del cambio con el estimador de Huber, con la regresión cuantílica en los cuantiles 0.1, 0.5 y 0.9 y en la escala de Box–Cox, donde 15 de ellos también son significativos. La Figura 3.6 muestra la trayectoria de los efectos principales en los cuatro años.

![Trayectoria de efectos promedio clave del modelo final, 2018–2024, con intervalos de confianza de 95% agrupados por hogar. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16.](../../reports/figures/interpretacion_modelo_final/trayectorias_efectos_clave.png){#fig:trayectorias}

| | 2018 | 2024 | MCO | Huber | Mediana | Box–Cox |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mujer | −31.1 | −28.0 | 3.1* | 3.2 | 3.4 | 2.7* |
| Licenciatura (M5) | 41.8 | 28.9 | −12.9* | −12.9 | −12.9 | −16.0* |
| Posgrado (M5) | 97.7 | 68.0 | −29.8* | −27.8 | −27.2 | −36.8* |
| Estrato medio bajo | 15.6 | 7.2 | −8.4* | −7.8 | −7.8 | −8.4* |
| Estrato medio alto | 21.3 | 9.2 | −12.1* | −11.1 | −10.9 | −12.7* |
| Estrato alto | 40.8 | 29.0 | −11.8* | −11.3 | −10.6 | −14.4* |
| Centro Norte | 4.7 | 9.6 | 4.9* | 5.3 | 5.2 | 5.1* |
| Norte | 9.7 | 20.3 | 10.7* | 9.8 | 10.3 | 10.7* |
| Sur | −14.9 | −8.2 | 6.7* | 6.1 | 6.3 | 6.1* |
| Menos de 2,500 habitantes | −2.3 | −5.8 | −3.5* | −3.0 | −2.5 | −3.3* |
| Tamaño de empresa: no sabe | 4.1 | 11.4 | 7.3* | 7.3 | 6.1 | 6.8 |
| Funcionarios y directivos | 76.4 | 62.4 | −14.0* | −12.6 | −12.6 | −21.2* |
| Profesionistas y técnicos | 34.7 | 27.6 | −7.1* | −7.5 | −8.9 | −8.1* |
| Auxiliares administrativos | 13.3 | 7.1 | −6.3* | −5.1 | −4.0 | −6.1* |
| Sector gobierno | 20.7 | 9.4 | −11.2* | −11.2 | −12.1 | −14.0* |
| Sector educación y salud | 17.6 | 10.0 | −7.6* | −6.5 | −6.0 | −8.1* |

: Los 16 efectos del modelo final con cambio 2018–2024 significativo tras la corrección de Holm, y el mismo cambio con el estimador de Huber, con la regresión de la mediana y en la escala de Box–Cox con λ = 0.25. * Cambio significativo al 5% con la corrección de Holm sobre los 61 efectos (no se calculó para Huber ni para la mediana). Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:cambios}

Los cambios significativos forman tres movimientos:

1. **Compresión en la parte alta.** Perdieron ventaja relativa las características asociadas con los ingresos más altos:
   - la Licenciatura (−12.9 pp) y el Posgrado (−29.8 pp);
   - las ocupaciones de funcionarios y directivos (−14.0 pp), profesionistas y técnicos (−7.1) y auxiliares administrativos (−6.3);
   - los sectores de gobierno (−11.2 pp) y de educación y salud (−7.6);
   - los estratos socioeconómicos más altos (de −8.4 a −12.1 pp).
2. **Reconfiguración territorial.** El Norte (+10.7 pp), el Centro Norte (+4.9) y el Sur (+6.7) mejoraron frente al Centro. La ventaja del Norte se duplicó y la desventaja del Sur se redujo casi a la mitad. Como las tres regiones se miden frente al Centro, su movimiento común indica que el Centro perdió posición relativa, como la Ciudad de México frente a 13 entidades. Al mismo tiempo, la desventaja rural creció de 2.3% a 5.8% (−3.5 pp).
3. **Reducción moderada de la brecha de género:** 3.1 pp en total, en todos los tamaños de localidad y en todas las regiones salvo el Sur (sección 3.5).

El cambio restante, el de la categoría *No sabe* del tamaño de la empresa, no tiene una lectura sustantiva.

**Lo que no cambió.** Las primas de la seguridad social, el contrato y la inserción laboral, el gradiente por tamaño de la empresa, las brechas por lengua indígena y autoadscripción y las diferencias por estado conyugal, parentesco y composición del hogar se mantuvieron entre 2018 y 2024. La forma de los perfiles de edad y de horas también fue muy parecida en los cuatro años.

**El caso de 2020.** La prueba de estabilidad en los cuatro años rechaza en 26 de los 61 efectos, más de los 16 que cambian entre 2018 y 2024. La diferencia se debe sobre todo a 2020. Ese año aumentaron la prima del contrato (25.2%) y la del trabajo subordinado con contrato (37.8%), y las localidades rurales pasaron a tener un ingreso 6.2% mayor que las ciudades grandes. En cambio, cayeron las primas de alojamiento (0.4%) y construcción (5.5%). La pandemia cambió quién tenía ingresos laborales, así que estos picos reflejan probablemente quién conservó su trabajo más que un cambio en lo que se paga. Por eso el contraste principal es 2018–2024.

El modelo describe estos cambios, pero no identifica sus causas. En el capítulo 4 discuto explicaciones posibles.

> **Implementación:** notebook 16, secciones 8 y 8.1; robustez de los cambios en la sección 9.

## 3.10 Robustez y sensibilidad {#sec:robustez}

Esta sección responde cuatro preguntas sobre los resultados anteriores, sin cambiar el modelo final:

1. ¿Dependen de mezclar a subordinados e independientes en una sola ecuación?
2. ¿Dependen de las colas de la distribución?
3. ¿Dependen de la escala logarítmica?
4. ¿Dependen de no usar los factores de expansión?

Antes de ejecutar los cálculos fijé las reglas para leerlos, de modo que el resultado no influyera en la conclusión:

- **Colas:** un efecto es robusto si con Huber y con la mediana tiene el mismo signo que con MCO y cae dentro de su intervalo de confianza de 95%. Si no, reporto el rango entre la mediana y MCO como incertidumbre de especificación.
- **Escala:** una conclusión es robusta si el signo del efecto y la dirección del cambio entre 2018 y 2024 coinciden en logaritmo y en Box–Cox con $\lambda = 0.25$. Señalo las diferencias mayores a 3 pp.
- **Grupos:** la regla se describe en la sección 3.10.1.

El Cuadro 3.7 resume los efectos principales de 2024 con todas las variantes.

| | MCO | Huber | p10 | p50 | p90 | Box–Cox | Medias ponderadas | MCP con factor |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Mujer | −28.0 | −23.4 | −32.0 | −21.2 | −20.2 | −25.2 | −24.9 | −26.3 |
| Habla lengua indígena | −16.5 | −14.1 | −17.4 | −12.7 | −8.4 | −13.9 | −16.5 | −14.1 |
| Licenciatura o profesional | 28.9 | 27.6 | 15.2 | 26.7 | 41.2 | 32.9 | 29.4 | 28.4 |
| Posgrado | 68.0 | 66.4 | 50.6 | 65.8 | 87.7 | 82.2 | 68.4 | 70.6 |
| Con seguridad social | 16.2 | 16.6 | 25.4 | 17.4 | 11.4 | 14.0 | 16.2 | 13.7 |
| Con contrato escrito | 17.5 | 15.5 | 26.6 | 13.9 | 11.2 | 17.5 | 17.5 | 18.1 |
| Subordinado con contrato^a^ | 21.7 | 19.9 | 144.3 | 20.7 | −27.1 | 12.3 | 21.5 | 18.1 |
| Subordinado sin contrato^a^ | 3.6 | 3.8 | 93.0 | 6.0 | −34.5 | −5.3 | 3.4 | 0.0 |
| Región Norte | 20.3 | 19.8 | 16.1 | 20.4 | 21.3 | 20.5 | 18.1 | 20.2 |
| Región Sur | −8.2 | −7.7 | −12.2 | −7.1 | −3.0 | −7.4 | −6.7 | −8.7 |
| Menos de 2,500 habitantes | −5.8 | −5.8 | −14.2 | −5.7 | −2.4 | −5.8 | −7.0 | −9.3 |

: Efectos promedio clave en 2024 con el modelo final estimado de otras formas: MCO, Huber, regresión cuantílica (p10, p50, p90), Box–Cox con λ = 0.25, medias ponderadas por el factor de expansión (E1) y mínimos cuadrados ponderados con el factor (E2). ^a^ Frente a trabajo independiente. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:robustez}

### 3.10.1 Subordinados e independientes {#sec:rob_grupos}

**¿La escala depende de mezclar los dos grupos?** El perfil de Box–Cox conjunto dio $\hat\lambda$ de 0.22 a 0.25 (sección 2.6.2). Como la desviación residual de los independientes casi duplica la de los subordinados, sospeché que esa $\hat\lambda$ podía deberse a mezclar dos poblaciones. Antes de estimar el perfil por grupo fijé tres escenarios:

- **Escenario 1:** si $\hat\lambda$ es menor o igual a 0.10 en los subordinados y mayor a 0.10 en los independientes, la $\hat\lambda$ conjunta proviene de mezclar los grupos.
- **Escenario 2:** si ambos grupos tienen $\hat\lambda$ de 0.15 o más, el costo del logaritmo es general.
- **Intermedio:** cualquier otro resultado, que reportaría sin forzar una conclusión.

El resultado fue intermedio, y en la dirección opuesta a la que sospechaba. Entre los subordinados y los independientes, respectivamente:

- $\hat\lambda$ va de 0.25 a 0.28 y de 0.10 a 0.12;
- el logaritmo captura de 81% a 88% y de 98% a 99% de la ganancia de transformar;
- la asimetría de los residuos en logaritmo va de −1.15 a −1.28 y de −0.58 a −0.66.

Los independientes, pese a su mayor varianza, están muy cerca del logaritmo. El costo de esta escala se concentra en los subordinados, probablemente porque sus ingresos se agrupan más alrededor del centro y el logaritmo estira su cola baja. La $\hat\lambda$ conjunta, por lo tanto, no se explica por mezclar los grupos.

**Ecuaciones separadas.** Estimé el modelo final sin los términos de subordinación, por año y por grupo (Cuadro 3.8). Su $R^2$ va de 0.507 a 0.526 entre los subordinados y de 0.402 a 0.472 entre los independientes. Los efectos conjuntos promedian situaciones muy distintas:

- **Brecha de género:** de 21.1% a 23.9% entre los subordinados y de 45.6% a 49.8% entre los independientes.
- **Seguridad social:** de 17.2% a 18.1% más entre los subordinados y de 1.0% a 5.3% más entre los independientes.
- **Lengua indígena:** de 5.8% a 11.3% menos entre los subordinados y de 20.7% a 24.8% menos entre los independientes.
- **Ventaja del Norte:** de 6.5% a 18.1% entre los subordinados y de 19.1% a 41.6% entre los independientes.
- **Escolaridad:** las primas de Licenciatura y Posgrado, en cambio, son parecidas en ambos grupos.

| | Conjunto 2018 | Conjunto 2024 | Subordinados 2018 | Subordinados 2024 | Independientes 2018 | Independientes 2024 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mujer | −31.1 | −28.0 | −23.9 | −21.1 | −49.8 | −45.9 |
| Habla lengua indígena | −14.2 | −16.5 | −5.8 | −8.8 | −20.7 | −22.7 |
| Licenciatura o profesional | 41.8 | 28.9 | 37.2 | 25.8 | 43.6 | 27.5 |
| Posgrado | 97.7 | 68.0 | 89.6 | 61.7 | 103.0 | 61.6 |
| Con seguridad social | 16.0 | 16.2 | 18.1 | 17.5 | 2.3† | 4.2 |
| Con contrato escrito | 17.9 | 17.5 | 21.6 | 21.8 | – | – |
| Región Norte | 9.7 | 20.3 | 6.5 | 16.2 | 19.1 | 29.2 |
| Región Sur | −14.9 | −8.2 | −11.4 | −6.1 | −17.7 | −7.1 |
| Menos de 2,500 habitantes | −2.3 | −5.8 | −3.0 | −7.4 | −4.2† | −2.3† |
| Personas | 120,054 | 141,578 | 88,185 | 104,929 | 26,726 | 31,444 |
| $R^2$ | 0.546 | 0.537 | 0.523 | 0.526 | 0.472 | 0.442 |

: Efectos promedio en el modelo conjunto y en ecuaciones separadas para subordinados e independientes, 2018 y 2024. Las referencias son las del Cuadro 3.1; el contrato solo aplica a subordinados. Fuente: elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16. {#tbl:grupos}

Los cambios significativos entre 2018 y 2024 son distintos en cada grupo:

- **Subordinados:** se repiten casi todos los del modelo conjunto. La brecha de género se redujo 2.8 pp. Cayeron las primas de Licenciatura (−11.4 pp) y Posgrado (−27.9 pp), de las tres ocupaciones mejor pagadas, de los sectores de gobierno y de educación y salud y de los estratos altos. El Norte (+9.8 pp), el Centro Norte (+5.3) y el Sur (+5.4) mejoraron frente al Centro, y la desventaja rural creció (−4.4 pp).
- **Independientes:** solo es significativa la reducción de la desventaja del Sur (+10.6 pp). Con menos observaciones y una varianza mayor, los demás cambios no alcanzan significancia.

**Personas sin trabajo principal.** Entre 3.5% y 4.9% de la muestra tiene ingreso laboral pero no reporta un trabajo principal, así que solo está en el modelo conjunto. Su ingreso mediano es de 2,935 a 3,913 pesos trimestrales, contra 14,902 a 24,858 del resto, y entre 57% y 61% son mujeres.

### 3.10.2 Colas de la distribución {#sec:rob_colas}

Estimé el modelo final con el estimador de Huber y con la regresión cuantílica en los cuantiles 0.1, 0.5 y 0.9 (sección 2.7). Los tres estimadores son lineales en los coeficientes, así que los efectos promedio se calculan con los mismos escenarios contrafactuales. Huber da un peso menor que uno a cerca de 24% de las observaciones.

Con la regla fijada, entre 30 y 35 de los 61 efectos de cada año son robustos a las colas. Que un efecto no lo sea no significa que esté mal estimado, sino que difiere a lo largo de la distribución:

- **Brecha de género:** su magnitud no es robusta, pero su reducción sí (sección 3.5).
- **Escolaridad:** las primas crecen de la parte baja a la alta de la distribución, y su caída entre 2018 y 2024 aparece en todos los cuantiles.
- **Seguridad social, contrato e inserción laboral:** sus primas son mucho mayores en la parte baja (sección 3.6).
- **Regiones:** el Norte y el Sur conservan el signo con los cinco estimadores en los cuatro años; el Centro Norte también, salvo en el cuantil 0.1 de 2018 (−1.8%). Los tres contrastes regionales cumplen la regla en dos o tres de los cuatro años.

Una limitación: los errores estándar de Huber y de la regresión cuantílica no están agrupados por hogar. Un *bootstrap* por hogares los corregiría, pero no lo realicé por su costo de cómputo: solo estos dos estimadores tardan media hora (sección 2.9).

### 3.10.3 Escala logarítmica frente a Box–Cox {#sec:rob_escala}

Estimé el modelo final con la variable dependiente $(y^{0.25} - 1)/0.25$, con la misma $\lambda$ en los cuatro años para conservar la comparabilidad. Para que los efectos fueran comparables con los del logaritmo, los calculé como la diferencia porcentual en la media geométrica del ingreso predicho, con errores por el método delta. Antes verifiqué el cálculo de tres formas:

- con $\lambda = 0$ reproduce el efecto lineal del logaritmo, con una diferencia máxima de $5.6 \times 10^{-17}$;
- usar $\ln y$ en lugar de $\ln(1+y)$ cambia los efectos a lo sumo 0.04 pp;
- como máximo 22 casos tienen un ingreso predicho no positivo y quedan fuera del cálculo.

Los resultados casi no cambian con la escala:

- **Coincidencia general:** 57 de los 61 efectos conservan el signo y la dirección del cambio entre 2018 y 2024. Los cambios significativos son 16 en logaritmo y 15 en Box–Cox; solo pierde significancia el de la categoría *No sabe* del tamaño de la empresa.
- **Primas educativas:** son mayores en Box–Cox. La del Posgrado es de 119.0% en 2018 y de 82.2% en 2024, frente a 97.7% y 68.0% en logaritmo. Su caída es igual o mayor.
- **Excepciones:** el trabajo subordinado sin contrato frente al independiente cambia de signo (3.6% en logaritmo y −5.3% en Box–Cox en 2024), así que no lo interpreto. Otros tres efectos invierten la dirección de cambios menores a 1.5 pp.
- **Magnitudes:** 18 efectos difieren en más de 3 pp en algún año, sin cambiar la conclusión.

### 3.10.4 Ponderadores y diseño muestral {#sec:rob_ponderacion}

Hasta aquí, los efectos promedian sobre la muestra sin factores de expansión, con errores agrupados por hogar. Probé dos alternativas:

- **E1, medias ponderadas:** los mismos coeficientes de MCO, pero con escenarios promediados con el factor de expansión. Es el efecto promedio para la población con ingreso laboral.
- **E2, mínimos cuadrados ponderados:** el modelo estimado con el factor de expansión como peso y con errores agrupados por unidad primaria de muestreo (UPM).

Los resultados fueron:

- **E1 casi no mueve los efectos:** la diferencia media es de 0.2 pp. La excepción es la brecha de género, que es entre 1.8 y 3.1 pp menor con ponderación: 24.9% frente a 28.0% en 2024.
- **E2 los mueve más:** la diferencia media es de 1.7 pp. La prima del Posgrado sube a 106.8% en 2018, frente a 97.7%, y la de la seguridad social baja a 11.9%–13.8%, frente a 15.0%–16.2%. Según @solon2015, una diferencia así entre el estimador ponderado y el no ponderado indica que los efectos varían entre grupos de población de una forma que el modelo no captura. No indica que uno de los dos sea el correcto.
- **Los errores por UPM son apenas mayores que por hogar:** la mediana de la razón entre ambos es de 1.02 a 1.04, con un máximo de 1.37 a 1.47. La inferencia agrupada por hogar es razonable.

> **Implementación:** notebook 16, sección 9 (subsecciones 9.1 a 9.5).

## 3.11 Síntesis del capítulo {#sec:sintesis3}

**Resultados que resisten todas las pruebas:**

- la asociación positiva de la escolaridad con el ingreso, creciente con el nivel, y la caída de las primas de la educación superior entre 2018 y 2024;
- una brecha de género de al menos 20% entre personas comparables, que se redujo alrededor de 3 pp en todas las regiones salvo el Sur;
- la división norte–sur: la ventaja del Norte se amplió y la desventaja del Sur se redujo frente al Centro;
- el aumento de la desventaja rural;
- la estabilidad de las primas de seguridad social y de contrato.

**Resultados cuya magnitud depende del estimador, la escala o el grupo:**

- la brecha de género: de 21% a 28% en 2024 según el estimador, y de 21% entre subordinados a 46% entre independientes;
- las primas educativas, mayores en Box–Cox y en la parte alta de la distribución;
- las primas de seguridad social, contrato e inserción laboral, mucho mayores en la parte baja;
- la comparación entre el trabajo subordinado sin contrato y el independiente, que no debe interpretarse.

**En el territorio,** la mayor parte de la brecha bruta se debe a las características de quienes viven en cada lugar. Aun así, alrededor de una quinta parte de la desventaja del Sur rural y dos tercios de la ventaja de las ciudades grandes del Norte persisten entre personas comparables.

En el capítulo 4 retomo estos resultados para responder las cuatro hipótesis y discutir sus limitaciones.

<!--
Notas para revisión (se eliminan en la versión final):
1. El Markdown enlaza las PNG del notebook 16, con títulos internos sin acentos. Las versiones definitivas son los PDF que genera el notebook 17, con otro diseño en la Figura 3.4 (cuadrícula de 2 × 2).
2. Tres cifras de la síntesis escrita del notebook 16 (sección 10) difieren ligeramente de las tablas, y el capítulo usa las de las tablas:
   - la brecha de género con medias ponderadas es entre 1.8 y 3.1 pp menor (el notebook dice 2.5–3.1; en 2020 es 1.8);
   - el Centro Norte cambia de signo en el cuantil 0.1 de 2018 (−1.8%), así que no todos los contrastes regionales conservan el signo con los cinco estimadores;
   - la reducción de la brecha de género es de 3.2 pp con Huber y 3.4 con la mediana (el notebook dice 3.3 y 3.3, restando cifras ya redondeadas).
3. Con la exportación de coeficientes de M5 de la corrida de referencia se podrá describir la brecha de género por estado conyugal y por presencia de menores (bloque género × ciclo de vida).
4. Las explicaciones de los cambios (por ejemplo, la política de salario mínimo y la zona libre de la frontera norte) van en el capítulo 4, con sus referencias.
-->
