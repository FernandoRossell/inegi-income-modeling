# Introducción {#sec:introduccion .unnumbered}

El ingreso por trabajo es una de las principales fuentes de bienestar de los hogares mexicanos, y se distribuye de manera muy desigual. Personas con distinta escolaridad, sexo, tipo de empleo o lugar de residencia obtienen ingresos laborales muy diferentes. Entender qué factores se asocian con esas diferencias, y si su importancia cambia con el tiempo y entre regiones, es útil tanto para describir la desigualdad como para pensar en las políticas que la afectan.

Entre 2018 y 2024 el país vivió cambios que podían alterar esos factores. En 2020 la pandemia de COVID-19 interrumpió buena parte de la actividad económica. A partir de 2019, una nueva política de salario mínimo casi triplicó en términos nominales el salario mínimo general, de 88.36 a 248.93 pesos diarios, y lo duplicó en la frontera norte desde el primer año [@conasami2018; @conasami2023]. En el mismo periodo, según mis cálculos con la ENIGH, el índice de Gini del ingreso corriente de los hogares bajó de 43.8 a 40.1 (sección 1.7).

En esta tesina analizo los determinantes del ingreso laboral en México con los microdatos de la Encuesta Nacional de Ingresos y Gastos de los Hogares (ENIGH) de 2018, 2020, 2022 y 2024. Estimo qué características de las personas, de su trabajo, de su hogar y de su territorio se asocian con un ingreso mayor o menor, y si esas asociaciones cambiaron entre 2018 y 2024.

## Antecedentes

**Escolaridad y experiencia.** La referencia clásica es la ecuación de ingresos de @mincer1974, que relaciona el logaritmo del ingreso con los años de escolaridad y con un perfil cóncavo de experiencia. En su revisión de más de mil estimaciones para 139 países, @psacharopoulos2018 encuentran que el rendimiento privado promedio de un año de escolaridad es de alrededor de 9%. La literatura posterior muestra también que los perfiles de ingreso no son paralelos entre niveles educativos [@heckman2006], y que la interpretación causal de estas asociaciones exige estrategias de identificación que una encuesta transversal no ofrece [@angrist2009]. Para América Latina, @lustig2013 documentan que la caída de la desigualdad en la década de 2000, en México incluido, se asoció con la reducción de la prima por calificación y con transferencias públicas más progresivas.

**Brecha de género.** Las diferencias de ingreso entre mujeres y hombres persisten aun después de controlar la escolaridad y la experiencia. La literatura las relaciona con la ocupación, con la remuneración de la flexibilidad laboral y con la maternidad [@goldin2014; @blau2017].

**Territorio.** En México, las disparidades de ingreso entre entidades se redujeron durante buena parte del siglo XX, pero ese proceso de convergencia se detuvo [@esquivel1999]. @chiquiar2005 muestra que la convergencia se rompió a partir de mediados de la década de 1980, en coincidencia con la apertura comercial. A escala urbana, los trabajadores de ciudades grandes obtienen salarios mayores, en parte porque acumulan habilidades más rápido [@glaeser2001]. El antecedente oficial más cercano a este trabajo es el del Banco de México, que usa la ENIGH para medir el índice de Gini por región y descomponerlo por fuente de ingreso [@banxico_gini2024].

**Salario mínimo.** Con datos administrativos, @campos2021 encuentran que duplicar el salario mínimo en la frontera norte en 2019 elevó los ingresos de los trabajadores formales, sobre todo en la parte baja de la distribución, sin efectos significativos sobre el empleo.

**Qué agrega esta tesina.** Los análisis regionales con la ENIGH suelen describir la desigualdad del ingreso de los hogares. Este trabajo se ubica en otro nivel y aporta cinco elementos:

- **La persona como unidad:** pregunta cuánto de las diferencias de ingreso laboral persiste entre personas con las mismas características observadas.
- **Una especificación común:** usa la misma especificación en los cuatro levantamientos y contrasta formalmente qué cambió, con corrección por comparaciones múltiples.
- **Heterogeneidad territorial:** permite que la brecha de género y la desventaja rural difieran entre regiones.
- **Composición frente a brecha territorial:** separa la parte de la brecha territorial que se debe a quién vive en cada lugar de la que persiste entre personas comparables.
- **Reproducibilidad:** todo el proceso es reproducible a partir de un repositorio público.

## Pregunta, objetivos e hipótesis

La pregunta de investigación es:

> ¿Qué factores individuales, educativos, laborales, del hogar y territoriales explican las diferencias en el ingreso laboral de la población mexicana, y cómo ha variado la importancia de estos factores entre distintas regiones del país y a través del tiempo?

El objetivo general es estimar, con herramientas estadísticas interpretables, la relación entre el ingreso laboral y esas características, y estudiar su evolución entre 2018 y 2024 y su variación territorial. Los objetivos específicos son:

- describir la distribución del ingreso laboral y sus diferencias regionales;
- evaluar si conviene incorporar indicadores agregados de desigualdad, como el índice de Gini;
- construir variables comparables entre los cuatro levantamientos;
- estimar modelos que cuantifiquen la asociación de cada determinante con el ingreso;
- comparar su magnitud entre años y territorios;
- discutir las limitaciones del análisis, en particular las que impiden una interpretación causal.

La hipótesis general es que las características individuales, educativas, laborales y territoriales se asocian de manera significativa con el ingreso laboral, y que su importancia relativa cambió entre regiones y en el tiempo. De ella derivan cuatro hipótesis específicas:

- **H1.** La escolaridad presenta una asociación positiva con el ingreso laboral.
- **H2.** Existen diferencias de ingreso por género aun después de controlar por variables observables como la educación, la edad, la ocupación y la experiencia laboral.
- **H3.** Las características económicas y sociales de la región de residencia contribuyen a explicar parte de la variabilidad del ingreso laboral.
- **H4.** La importancia relativa de los principales determinantes del ingreso cambió entre los levantamientos de 2018, 2020, 2022 y 2024.

## Datos y estrategia

**Por qué cuatro levantamientos.** Elegí la ENIGH porque registra el ingreso de cada persona por fuente, junto con las características de su trabajo, su hogar y su vivienda, en una serie comparable. Los cuatro levantamientos cubren momentos distintos (sección 1.1):

- 2018, antes de la pandemia y de los aumentos al salario mínimo;
- 2020, durante la pandemia;
- 2022, la recuperación;
- 2024, el levantamiento más reciente.

Cada uno es un corte transversal: la encuesta no sigue a las mismas personas, así que comparo poblaciones, no trayectorias individuales.

**Unidad de análisis.** La persona de 18 años o más con ingreso laboral o de negocio positivo. La muestra tiene de 120 mil a 142 mil personas por año. La variable de respuesta es el logaritmo del ingreso laboral trimestral nominal, que permite comparar brechas porcentuales entre años sin deflactar.

**Estrategia.** El trabajo prioriza la explicación sobre la predicción:

- **Estimación:** estimo por mínimos cuadrados un modelo para cada año, con errores estándar agrupados por hogar.
- **Especificación:** la construí con una escalera de modelos evaluada fuera de muestra, con reglas fijadas antes de ver los resultados.
- **Lectura:** el modelo final se interpreta con efectos promedio contrafactuales, y los cambios entre años se contrastan con corrección por comparaciones múltiples.
- **Robustez:** las conclusiones se someten a estimadores robustos, a regresión cuantílica, a otra escala de la variable dependiente y a ponderadores.

**Un proceso revisado.** El análisis se construyó por etapas, y cada etapa se revisó antes de pasar a la siguiente. Varias revisiones cambiaron decisiones importantes:

- uniones entre tablas que duplicaban personas;
- una primera versión del modelo que mezclaba variables del hogar con las de la persona;
- contrastes que creaban combinaciones imposibles;
- una interpretación sin pruebas de robustez.

A lo largo de la tesina explico qué revisé en cada etapa, qué encontré y qué cambié.

**Reproducibilidad.** El documento no incluye código. Todo el análisis está en notebooks de Python de un repositorio público, en la versión etiquetada `tesis-v1`. Cada notebook declara su unidad de análisis y contiene su propio código. Cada sección metodológica cierra con un recuadro que enlaza al notebook donde está implementada. Los cuadros y las figuras provienen de las tablas que exportan esos notebooks.

## Principales resultados

Los resultados se resumen en cinco puntos:

- **Escolaridad:** frente a la Secundaria, la Licenciatura se asocia con un ingreso típico de 43% a 65% mayor y el Posgrado, con uno de 110% a 172% mayor. Ambas primas cayeron entre 2018 y 2024.
- **Género:** entre personas comparables, las mujeres tienen un ingreso típico 28% a 31% menor que los hombres. La brecha es de alrededor de 22% entre asalariados y de casi 50% entre independientes, y se redujo 3.1 puntos porcentuales en todas las regiones salvo el Sur.
- **Territorio:** frente al Centro, el Norte tiene ingresos de 10% a 24% mayores y el Sur, de 8% a 15% menores. La mayor parte de la brecha bruta entre territorios se debe a las características de quienes viven en cada lugar, pero una parte persiste entre personas comparables.
- **Cambios:** 16 de 61 efectos cambiaron entre 2018 y 2024. Las ventajas asociadas con los ingresos más altos se comprimieron, el Norte se alejó del Centro y el Sur se acercó. Las primas del empleo formal no cambiaron.
- **Robustez:** estas conclusiones resisten las pruebas de robustez. La magnitud de la brecha de género y de las primas educativas sí depende del estimador.

## Estructura del documento

El capítulo 1 describe la ENIGH, la construcción de las bases y sus retos, y el universo de análisis. El capítulo 2 presenta los modelos en el orden en que los construí, las pruebas de sus supuestos y los arreglos que adopté. El capítulo 3 presenta los resultados del modelo final y sus pruebas de robustez. El capítulo 4 responde las hipótesis, discute posibles explicaciones de los cambios y señala las limitaciones y el trabajo futuro. Los apéndices documentan cómo reproducir el análisis, qué hace cada notebook, cómo se homologaron las variables entre años y las decisiones metodológicas principales.

<!--
Notas para revisión (se eliminan en la versión final):
1. Referencias nuevas verificadas: psacharopoulos2018 y esquivel1999 (EconPapers) y chiquiar2005 (IDEAS/RePEc y Scilit). La afirmación sobre Chiquiar (ruptura desde mediados de los ochenta, en coincidencia con la apertura comercial) proviene de cómo la describen otros trabajos; conviene confirmarla con el artículo.
2. La frase sobre Goldin y Blau y Kahn (ocupación, flexibilidad y maternidad) resume la literatura citada; revisar si se quiere más detalle.
3. Cuando se agregue el apéndice de tablas completas de regresión (después de la corrida de referencia), mencionarlo en el párrafo de estructura.
4. "Casi triplicó": 248.93 / 88.36 = 2.82 en términos nominales.
-->
