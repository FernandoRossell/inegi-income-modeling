# 4. Conclusiones {#sec:conclusiones}

La pregunta que guió este trabajo fue qué factores individuales, educativos, laborales, del hogar y territoriales explican las diferencias en el ingreso laboral en México, y cómo cambió su importancia entre regiones y entre 2018 y 2024. Para responderla construí cuatro bases de personas adultas con ingreso laboral positivo, de 120 mil a 142 mil observaciones por año, a partir de los microdatos de la ENIGH. Sobre ellas estimé un modelo de regresión del logaritmo del ingreso, interpretado con efectos promedio contrafactuales y sometido a pruebas de robustez.

En este capítulo respondo las hipótesis, resumo qué permitió medir cada herramienta y qué aprendí al revisar el trabajo, discuto posibles explicaciones de los cambios observados y cierro con las limitaciones y el trabajo futuro.

## 4.1 Respuesta a las hipótesis {#sec:hipotesis}

El Cuadro 4.1 resume la respuesta a cada hipótesis específica. Las secciones siguientes la desarrollan.

| Hipótesis | Resultado | Evidencia principal | Secciones |
| --- | --- | --- | --- |
| H1. La escolaridad presenta una asociación positiva con el ingreso laboral. | Se sostiene | Prima frente a Secundaria de 43% a 65% para la Licenciatura y de 110% a 172% para el Posgrado (M3). Cerca de 70% de la prima se mantiene dentro de la misma ocupación. Las primas cayeron entre 2018 y 2024. | 3.3 y 3.4 |
| H2. Existen diferencias por género aun después de controlar por características observables. | Se sostiene | Brecha de 28% a 31% con MCO, de 21% a 28% en 2024 según el estimador. Es de 21% a 24% entre subordinados y de 46% a 50% entre independientes. Se redujo 3.1 pp, salvo en el Sur. | 3.5 |
| H3. La región de residencia contribuye a explicar el ingreso laboral. | Se sostiene, con matices | El Norte supera al Centro en 10% a 24% y el Sur queda 8% a 15% por debajo. La mayor parte de la brecha bruta se debe a las características de las personas. El modelo mide la región, no qué rasgos de ella importan. | 3.8 |
| H4. La importancia relativa de los determinantes cambió entre 2018 y 2024. | Se sostiene en parte | Cambiaron 16 de 61 efectos tras la corrección de Holm: escolaridad superior, ocupaciones mejor pagadas, regiones y brecha de género. Seguridad social, contrato y tamaño de la empresa se mantuvieron. | 3.9 |

: Respuesta a las hipótesis específicas. Las cifras son diferencias porcentuales en la media geométrica de $1+$ingreso entre personas con las mismas características observadas. Fuente: elaboración propia; capítulo 3. {#tbl:hipotesis}

### 4.1.1 Escolaridad (H1)

La escolaridad es el determinante con las asociaciones más grandes y con el gradiente más claro. En la asociación total (M3), frente a quien concluyó la Secundaria:

- la Licenciatura se asocia con un ingreso típico de 43% a 65% mayor;
- el Posgrado, con uno de 110% a 172% mayor.

Dentro del nivel, cada grado aprobado agrega de 2.4% a 2.9% (M5). Alrededor de 30% de la prima de la educación superior pasa por la ocupación y el sector a los que da acceso; el resto se observa entre personas con el mismo tipo de trabajo. La prima es mayor en la parte alta de la distribución y crece en la primera mitad de la vida laboral. Los perfiles de ingreso por edad no son paralelos entre niveles educativos, como supone la ecuación de Mincer original.

El resultado más notable es que **las primas cayeron**. Entre 2018 y 2024, la de la Licenciatura bajó de 65% a 43% y la del Posgrado, de 172% a 110%. La caída aparece dentro de la ocupación, en los tres cuantiles estimados y en la escala de Box–Cox. La escolaridad sigue asociada con un ingreso mucho mayor, pero su ventaja relativa se redujo en seis años.

### 4.1.2 Brecha de género (H2)

Una mujer con la misma escolaridad, edad, ocupación, sector, horas, inserción laboral y lugar de residencia que un hombre tiene un ingreso típico 28% a 31% menor. La hipótesis se sostiene en los cuatro levantamientos y con todos los estimadores. Su magnitud, en cambio, depende de cómo se mida. En 2024 es de 28% con MCO, 23% con Huber y 21% en la mediana, y a lo largo de la distribución va de 32% en el cuantil 0.1 a 20% en el cuantil 0.9.

Tres rasgos de la brecha me parecen los más relevantes:

- **Es mucho mayor entre los independientes:** 46% a 50%, frente a 21% a 24% entre los subordinados. La brecha conjunta promedia dos realidades distintas.
- **Es mayor en el campo y en el Sur:** en 2024 va de 22% en las localidades de 100 mil habitantes o más a 35% en las rurales, y de 25% en el Centro a 32% en el Sur.
- **Se redujo, salvo en el Sur:** bajó 3.1 pp en total, con una magnitud parecida con todos los estimadores. En el Sur no cambió.

Esta brecha compara a mujeres y hombres que trabajan y tienen ingreso. No mide la diferencia en la decisión de trabajar, que es la principal limitación de este resultado (sección 4.5).

### 4.1.3 Territorio (H3)

El lugar de residencia se asocia con el ingreso aun entre personas comparables. Frente al Centro, el Norte tiene un ingreso típico de 10% a 24% mayor y el Sur, uno de 8% a 15% menor. Las entidades van de 27.5% menos en Guerrero a 39.4% más en Baja California, frente a la Ciudad de México, en 2024.

Las capas de la brecha territorial matizan este resultado. La mayor parte de la desigualdad bruta entre territorios se debe a quién vive en cada lugar: en el Sur rural, cerca de 70% de la brecha bruta corresponde a diferencias en escolaridad, edad, inserción laboral y otras características. Aun así, entre personas comparables persiste alrededor de una quinta parte de esa brecha. La ventaja de las ciudades grandes del Norte, en cambio, se mantiene en buena parte: en 2024, dos tercios de ella persisten con todos los controles.

Por eso la hipótesis se sostiene con dos matices:

- **El modelo mide la región, no sus rasgos.** La hipótesis habla de las características económicas y sociales de la región. Mi modelo identifica la región y el tamaño de localidad, pero no qué rasgos de ellos explican la diferencia. El único rasgo social que incluye es el estrato socioeconómico de la zona, que se asocia con un ingreso de 29% a 41% mayor en el estrato alto que en el bajo. Usé el índice de Gini por región solo como contexto descriptivo (sección 1.7): con cuatro regiones, un indicador regional no se puede separar del efecto de la propia región.
- **Las brechas son nominales.** No ajusté por costo de vida, así que parte de la ventaja del Norte y de la desventaja del Sur puede reflejar diferencias de precios.

### 4.1.4 Cambios entre 2018 y 2024 (H4)

La importancia de los determinantes cambió, pero no la de todos. De los 61 efectos, 16 cambiaron de manera significativa tras la corrección de Holm, y los 16 conservan la dirección del cambio con todos los estimadores y en la escala de Box–Cox. Forman tres movimientos:

- **Compresión en la parte alta:** perdieron ventaja la educación superior, las ocupaciones de dirección, profesionales y administrativas, el sector público y los estratos socioeconómicos altos.
- **Reconfiguración territorial:** el Norte, el Centro Norte y el Sur mejoraron frente al Centro, y 13 entidades mejoraron frente a la Ciudad de México. La desventaja rural, en cambio, creció.
- **Reducción moderada de la brecha de género**, en todas las regiones salvo el Sur.

Las primas de la seguridad social, el contrato y la inserción laboral, el gradiente por tamaño de la empresa y las brechas por lengua indígena no cambiaron.

### 4.1.5 La hipótesis general

La hipótesis general planteaba que las características individuales, educativas, laborales y territoriales se asocian de manera significativa con el ingreso, y que su importancia cambió entre regiones y en el tiempo. La primera parte se sostiene con claridad: 224 de los 244 efectos estimados son distintos de cero. La segunda, en parte:

- **En el tiempo:** cambiaron los determinantes asociados con los ingresos altos y con el territorio, no los del empleo formal.
- **Entre territorios:** varían la brecha de género, la desventaja rural y la prima de la seguridad social. En cambio, la prima educativa no difiere entre territorios lo suficiente para mejorar el modelo: el bloque escolaridad × territorio no cumplió la regla de selección (sección 2.5.5).

## 4.2 Qué permitió medir cada herramienta {#sec:herramientas_balance}

El Cuadro 4.2 relaciona cada herramienta con la pregunta que permitió responder y con el resultado que produjo. Complementa el Cuadro 2.1, que describe para qué usé cada una.

| Herramienta | Qué permitió medir o decidir | Resultado |
| --- | --- | --- |
| Escala logarítmica y perfil de Box–Cox | La escala del modelo y la comparación entre años sin deflactar | El primer modelo de 2024 explica 7% de la varianza en pesos y 46% en logaritmo; el logaritmo captura de 88% a 94% de la ganancia de transformar |
| Errores agrupados por hogar | Inferencia válida con personas que comparten hogar | Los errores agrupados por UPM son, en la mediana, apenas 2% a 4% mayores |
| Validación cruzada agrupada por hogar y BIC | Mejorar la especificación sin sobreajustar | El $R^2$ fuera de muestra pasó de 0.43–0.45 a 0.52–0.55; la mayor ganancia vino de la forma funcional |
| Regla de selección de interacciones fijada de antemano | Distinguir significancia estadística de mejora del modelo | Entraron 5 de 7 bloques; dos eran significativos, pero no mejoraban el modelo |
| Comparación entre M3 y M5 | La parte de la prima educativa que pasa por la ocupación | Cerca de 30% de la prima de Licenciatura y Posgrado |
| Efectos promedio contrafactuales | La lectura de un modelo con interacciones | 61 efectos por año, comparables entre años |
| Prueba $z$ con corrección de Holm | Separar los cambios reales de los debidos al azar | 16 de 61 cambios significativos entre 2018 y 2024 |
| Capas de la brecha territorial | Separar la composición de la brecha entre personas comparables | En el Sur rural, cerca de 70% de la brecha bruta es composición |
| Estimador de Huber y regresión cuantílica | Robustez a las colas y diferencias a lo largo de la distribución | Brecha de género de 20% a 32% según el punto de la distribución; la seguridad social y el contrato protegen la parte baja |
| Ecuaciones separadas por inserción laboral | Diferencias entre asalariados e independientes | Brecha de género de 21% a 24% entre subordinados y de 46% a 50% entre independientes |
| Box–Cox con $\lambda = 0.25$ y ponderadores | Sensibilidad a la escala y al diseño muestral | 57 de 61 efectos conservan signo y dirección del cambio; las medias ponderadas mueven los efectos 0.2 pp en promedio |
| Contracción bayesiana empírica | El ruido muestral de los efectos estatales | Contracción de 1.3% a 2.2%: los efectos estatales son precisos |

: Herramientas utilizadas, lo que permitió medir cada una y su resultado principal. Fuente: elaboración propia; capítulos 2 y 3. {#tbl:balance}

Dos lecciones atraviesan el cuadro. La primera es que, con 120 mil a 142 mil observaciones por año, casi todo es estadísticamente significativo. Las preguntas útiles fueron otras: si una variable mejora la predicción fuera de muestra, si un efecto es grande y si un cambio resiste la corrección por comparaciones múltiples. La segunda es que un mismo número puede depender de decisiones que no se ven en una tabla de coeficientes: la escala, el estimador, la ponderación o la variable de control. Por eso reporté cada resultado principal con sus alternativas.

## 4.3 Lo que aprendí al revisar el trabajo {#sec:revision}

El trabajo no siguió una línea recta. Cada etapa se revisó, y varias revisiones cambiaron decisiones importantes:

- **Construcción de las bases (capítulo 1):** encontré uniones entre tablas que duplicaban personas, etiquetas que cambiaban de significado entre años y una doble ponderación que inflaba la población entre 4.3 y 4.5 veces. Desde entonces, cada unión se valida por su cardinalidad y cada catálogo se homologa por código.
- **Primer modelo (sección 2.3):** su primera versión mezclaba variables del hogar con las de la persona y no verificaba los supuestos. La rehice con criterios de selección explícitos y diagnósticos completos.
- **Escolaridad (sección 2.5.3):** incluir los años de escolaridad junto con los niveles produjo una prima negativa para la licenciatura. Los grados relativos al nivel resolvieron la colinealidad.
- **Interpretación (secciones 2.8 y 3.1):** cambiar solo la subordinación creaba combinaciones imposibles, y la brecha de género por celda sugería más información de la que el modelo tiene. Los contrastes conjuntos y los márgenes por región y localidad corrigieron ambas lecturas.
- **Alcance de las conclusiones (sección 3.10):** la primera interpretación no tenía pruebas de robustez. Las agregué con reglas de lectura fijadas antes de ejecutarlas, y una de ellas dio un resultado contrario al que esperaba: el costo del logaritmo no proviene de mezclar asalariados e independientes.

De este proceso me quedo con tres prácticas: verificar la granularidad en cada paso, declarar los criterios antes de ver los resultados y reportar también lo que no funcionó. Los intentos descartados, como deflactar el ingreso dentro de los modelos, el diseño muestral por réplicas y el modelo multinivel, están documentados en el repositorio junto con sus razones.

## 4.4 Posibles explicaciones de los cambios {#sec:explicaciones}

El modelo describe los cambios entre 2018 y 2024, pero no identifica sus causas. A continuación discuto dos explicaciones que coinciden con parte de lo observado. Son hipótesis para trabajos posteriores, no resultados de esta tesina.

**La política de salario mínimo.** Entre 2018 y 2024 el salario mínimo general pasó de 88.36 a 248.93 pesos diarios. En la Zona Libre de la Frontera Norte se fijó en 176.72 pesos en 2019 y llegó a 374.89 en 2024 [@conasami2018; @conasami2023]. Un piso salarial que sube rápido comprime la parte baja de la distribución de los salarios. Varios resultados coinciden con esa explicación:

- **Compresión:** las primas medidas frente a niveles educativos y ocupaciones de ingreso bajo se redujeron.
- **Asalariados:** casi todos los cambios significativos ocurrieron entre los subordinados, a quienes se aplica el salario mínimo. Entre los independientes solo cambió la desventaja del Sur.
- **Frontera norte:** de las seis entidades con municipios en la zona fronteriza, cuatro están entre las 13 que mejoraron de manera significativa frente a la Ciudad de México: Baja California, Chihuahua, Tamaulipas y Coahuila. Baja California, cuyos cinco municipios de 2018 forman parte de la zona, tuvo el mayor cambio (+24.9 pp). Con datos administrativos, @campos2021 encuentran que duplicar el salario mínimo en esa zona elevó los ingresos, sobre todo en la parte baja de la distribución, sin efectos significativos sobre el empleo formal.

Otros resultados no encajan con esa explicación. La desventaja rural creció, aunque un piso salarial más alto debería favorecer a las localidades con ingresos más bajos; una razón posible es que en ellas pesa más el trabajo independiente o informal, al que el salario mínimo llega menos. Además, Colima, Baja California Sur y Aguascalientes mejoraron tanto como las entidades fronterizas sin pertenecer a la zona.

**Más personas con educación superior.** En la muestra, la proporción de personas con licenciatura o posgrado pasó de 17.7% en 2018 a 21.8% en 2024 (Cuadro 1.6). Una oferta mayor de egresados puede reducir su prima relativa. @lustig2013 documentan para la década de 2000 que la caída de la desigualdad en México se asoció con la reducción de la prima por calificación, junto con transferencias públicas más progresivas. La caída del Gini del ingreso de los hogares entre 2018 y 2024 (sección 1.7) es consistente con una compresión de este tipo.

Separar estas explicaciones requiere un diseño distinto, que compare grupos expuestos y no expuestos a la política salarial. Lo propongo como trabajo futuro (sección 4.6).

## 4.5 Limitaciones {#sec:limitaciones}

Los resultados deben leerse con siete limitaciones:

1. **Son asociaciones, no efectos causales.** El modelo no tiene una estrategia de identificación. La habilidad, la calidad de la escuela o la experiencia laboral real no se observan y pueden sesgar los coeficientes.
2. **Selección en el trabajo.** Solo observo a quien tiene ingreso laboral positivo. La decisión de trabajar no es aleatoria, sobre todo entre las mujeres, así que la brecha de género entre quienes trabajan puede diferir de la que existiría para toda la población [@heckman1979].
3. **Sin ajuste por costo de vida.** Las brechas territoriales pueden reflejar en parte diferencias de precios entre regiones.
4. **Diseño muestral simplificado.** Las estimaciones principales no están ponderadas y los errores se agrupan por hogar. Las sensibilidades con ponderadores y errores por UPM cambian poco los resultados, pero no sustituyen al diseño completo con sus réplicas.
5. **Inferencia de los estimadores robustos.** Los errores de Huber y de la regresión cuantílica no están agrupados por hogar.
6. **Homologación entre años.** Los años de escolaridad son aproximados, y la ocupación y el sector se agregaron en grupos amplios para que fueran comparables entre catálogos.
7. **Cortes transversales.** Cada levantamiento es una muestra distinta. Los cambios comparan poblaciones, no trayectorias de personas, y pueden reflejar cambios de composición, como ocurrió en 2020.

## 4.6 Trabajo futuro {#sec:futuro}

Cinco extensiones atenderían esas limitaciones y las preguntas que quedaron abiertas:

- **Modelar la participación.** Estimar la decisión de trabajar junto con el ingreso, con un modelo de selección [@heckman1979], permitiría evaluar cuánto cambia la brecha de género al considerar a quienes no tienen ingreso laboral.
- **Descomponer las brechas y sus cambios.** Una descomposición de @oaxaca1973 y @blinder1973 separaría, en cada brecha y en su cambio entre 2018 y 2024, la parte que se debe a la composición de la población y la que se debe a la remuneración de cada característica.
- **Evaluar la hipótesis del salario mínimo.** Un diseño que compare la zona fronteriza con el resto del país, y el empleo formal con el informal, permitiría poner a prueba la explicación de la sección 4.4.
- **Mejorar la comparación territorial y la inferencia.** Ajustar los ingresos por costo de vida regional, retomar el diseño muestral con las réplicas oficiales y estimar los errores de los estimadores robustos con un *bootstrap* por hogares.
- **Extender la serie.** Agregar el levantamiento de 2026 cuando se publique, con la misma especificación y las mismas reglas.

## 4.7 Reflexión final {#sec:reflexion}

Los determinantes clásicos del ingreso laboral siguen ahí: la escolaridad, la edad, el sexo, el tipo de empleo y el lugar donde se vive marcan diferencias grandes entre personas comparables. Lo que cambió entre 2018 y 2024 fue su magnitud. Las ventajas de quienes ya tenían los ingresos más altos se redujeron, el norte se alejó del centro, el sur se acercó y la brecha de género se cerró un poco, salvo en el Sur. Medir esos cambios con cuidado requirió más trabajo en los datos y en las pruebas que en el modelo mismo, y esa es quizá la principal enseñanza de esta tesina.

<!--
Notas para revisión (se eliminan en la versión final):
1. Referencias nuevas: conasami2018 y conasami2023 (verificadas en los boletines oficiales), campos2021 (verificada en RePEc), lustig2013 (verificada en EconPapers). Heckman (1979), Oaxaca (1973) y Blinder (1973) se citan de memoria y se verifican en la auditoría final.
2. La sección 4.4 se apoya en la decisión abierta 5 de reports/recorrido_y_resultados_determinantes.md: la hipótesis del salario mínimo queda como discusión y como trabajo futuro, no como análisis empírico.
3. El dato de los cinco municipios de Baja California proviene de la lista del boletín 004/2018 de la CONASAMI; conviene confirmarlo contra el catálogo de municipios de 2018.
-->
