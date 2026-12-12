# Plan de redacción de la tesina

**Estado (7-12-2026):** el resumen, la introducción y los capítulos 1 a 4 están en borrador (`tesis/borrador/`) y en LaTeX (`tesis/latex/capitulos/`); el documento compila sin advertencias. Los apéndices A a D también están escritos. Todo espera revisión.
**Título de trabajo:** *Determinantes del ingreso laboral y evolución de la desigualdad regional en México, ENIGH 2018–2024.*

## Decisiones

- **Voz:** primera persona del singular (analicé, construí, estimé).
- **Flujo en dos fases:**
  1. Borrador en Markdown, un archivo por capítulo en `tesis/borrador/`. Cada capítulo se revisa y se ajusta antes de pasar al siguiente.
  2. Proyecto LaTeX en `tesis/latex/`. Se verifica que compile localmente (TeX Live) y se entrega para compilarlo en el compilador propio.
- **Formato propio,** porque no hay plantilla oficial:
  - diseño sobrio de tesis;
  - citas autor-año APA 7 (biblatex con biber);
  - cuadros y figuras numerados por capítulo;
  - español de México: "Cuadro" y punto decimal.
- **Código:** el documento no lo incluye. Todo se referencia al repositorio en una versión fija, una etiqueta `tesis-v1` creada al entregar, mediante un comando `\nb{}` que enlaza cada notebook.
- **Notebook 17 de figuras y cuadros:**
  - lee solo las tablas exportadas por los notebooks anteriores;
  - genera figuras vectoriales en PDF, con estilo uniforme y acentos correctos, y cuadros en LaTeX con booktabs;
  - no agrega análisis. La indicación de `notebooks/siguientes_pasos.md` de no crear un notebook 17 se refería a análisis adicional.
- **Corrida de referencia al final:**
  - se agrega al notebook 16 la exportación de los coeficientes de M3 y M5;
  - se ejecuta la cadena 05 → 16 con tiempos registrados, unas 2.5 horas;
  - se lanza solo con confirmación explícita en ese momento.

  Sirve para el cuadro de esfuerzo de cómputo, para las tablas completas de regresión y como prueba de reproducibilidad.

**Supuestos confirmados (5-12-2026):**
- El economista citado es Mincer (1974).
- "Cómo se fue revisando con el programa" se refiere al proceso iterativo: qué se revisó en cada etapa, qué se encontró y qué se cambió. Es el hilo conductor de los capítulos 1 y 2.
- Los antecedentes y la literatura van dentro de la introducción; no hay capítulo de marco teórico.
- El resumen va solo en español.
- Si el programa pide declarar el uso de asistentes de IA, se agrega una nota breve en el apéndice de reproducibilidad.

## Estructura

| Parte | Contenido | Insumos |
| --- | --- | --- |
| Introducción (se escribe al final) | Qué hice, cómo y por qué. Por qué los cuatro levantamientos. Qué quería encontrar. Pregunta e hipótesis H1–H4. Antecedentes | `docs/planteamiento.md`, `reports/estado_del_arte_geografia_ingresos_ENIGH.md` |
| 1. Base de datos | ENIGH, sus tablas y su diseño. Construcción de las bases. Retos: uniones 1:N, etiquetas contaminadas, catálogos que cambian, faltantes frente a ceros, nominal frente a real. Limpieza, discrepancias y valores extremos. Universo de análisis. Estadística descriptiva | Notebooks 01–05, 08 y 12; revisiones 1–4; notebooks 06–09 (descriptivos); notebooks 10–11 (intentos descartados) |
| 2. Modelos, regresiones y verificación de supuestos | Herramientas. Primeros modelos y lo que revelaron. Cuadro de modelos. Escalera M0–M5. Cuadro de supuesto → prueba → arreglo. Selección de interacciones. Estimadores alternativos. Esfuerzo de cómputo | Notebooks 13, 14 y 15 |
| 3. Resultados | Escolaridad, género, ciclo de vida, inserción laboral, territorio (norte–sur, urbano–rural, capas, entidades), cambios 2018–2024 y robustez | Notebook 16 |
| 4. Conclusiones | Qué herramienta permitió cuantificar qué diferencia; respuesta a H1–H4; limitaciones; trabajo futuro | Todos |
| Apéndices | Reproducibilidad y cómputo; mapa notebook → sección; tablas completas de regresión; homologación de catálogos; registro de decisiones con su referencia | Todos |

## Convenciones del borrador

- **Citas:** `[@clave]`, contra `tesis/latex/referencias.bib`. Cada referencia se verifica (autores, año, revista, DOI) antes de la versión final.
- **Figuras:** `![Título](ruta){#fig:clave}`.
- **Cuadros:** el título va en una línea `: Título {#tbl:clave}`.
- **Implementación:** cada sección de metodología la indica, por ejemplo "Implementación: notebook 15, sección 7".
- **Fuente:** cada figura y cuadro la lleva, por ejemplo "Elaboración propia con datos de la ENIGH 2018–2024 (INEGI); notebook 16".
- **Cifras:** se toman de las tablas en `outputs/`. Al final se cotejan de forma automática contra esas tablas.
- **Figuras provisionales:** durante la fase en Markdown se usan las PNG de `reports/figures/`.

## Diseño del documento en LaTeX

Detalle de uso y compilación en `tesis/latex/LEEME.md`.

- **Motor:** pdfLaTeX con biber, para que compile igual en TeX Live, MiKTeX y Overleaf.
- **Página:** clase `scrbook` de KOMA-Script, a una cara, tamaño carta, 12 puntos e interlineado de 1.25.
- **Tipografía:** Palatino (`newpxtext` y `newpxmath`) y una monoespaciada para nombres de tablas y archivos.
- **Idioma:** español con "Cuadro", punto decimal y comillas “ ” de México.
- **Cuadros y figuras** al estilo APA 7:
  - la etiqueta en negritas en su propia línea y el título en cursivas debajo, ambos arriba;
  - nota y fuente debajo;
  - filetes de `booktabs`.
- **Referencias:** APA 7, alineadas a la izquierda. Las entradas en inglés llevan `langid = {english}` para que sus títulos aparezcan en tipo oración.
- **Repositorio:** `\nb{}`, `\nbnum{}`, `\repo{}` y `\revision{}` enlazan a GitHub en la etiqueta `tesis-v1`. El recuadro "Implementación" cierra cada sección de metodología.
- **Operadores matemáticos:** sin acento (`\max` como «max»), con `\unaccentedoperators`, porque la fuente de operadores no tiene la «á».
- **Páginas horizontales:** los cuadros muy anchos usan `\afterpage{\begin{landscape}...\end{landscape}}` (paquete `pdflscape`). No uso `sidewaystable`: el ajuste que alinea arriba las páginas de flotantes la desplaza fuera de la página.
- **Sincronía:** mientras un capítulo está en revisión, el Markdown es la fuente. Cada cambio se pasa al `.tex` y se coteja automáticamente que el texto y las cifras coincidan.

## Orden de trabajo

1. Capítulo 1 en Markdown y prueba de estilo en LaTeX (hecho; pendiente la revisión).
2. Capítulo 2 (hecho; pendiente la revisión). Sus cuadros con datos se generaron desde las tablas de `outputs/` y `reports/tables/`. La regresión M0 va en una página horizontal. El notebook 17 los reproducirá.
3. Capítulo 3 (hecho; pendiente la revisión). Sus ocho cuadros se generaron desde `outputs/interpretacion_modelo_final/`, y los 61 efectos del modelo final están en los Cuadros 3.1, 3.2 y 3.4. Las explicaciones de los cambios 2018–2024 quedaron para el capítulo 4.
4. Capítulo 4 (hecho; pendiente la revisión). Responde H1–H4 y la hipótesis general, resume qué midió cada herramienta y cómo se revisó el trabajo, y discute dos explicaciones de los cambios (salario mínimo y más personas con educación superior) como hipótesis, no como análisis. Agregó siete referencias; Heckman (1979), Oaxaca (1973) y Blinder (1973) están marcadas para verificar.
5. Introducción y resumen (hecho; pendiente la revisión). La introducción no lleva número de capítulo e incluye los antecedentes, con tres referencias nuevas verificadas (Psacharopoulos y Patrinos, 2018; Chiquiar, 2005; Esquivel, 1999). El resumen va en la parte preliminar, con palabras clave. El párrafo de apéndices de la introducción se ajusta cuando estén escritos.
6. Apéndices (hecho; pendiente la revisión). A: reproducibilidad (repositorio, datos, entorno, orden de ejecución y reglas de los notebooks); B: mapa de notebooks a secciones; C: homologación de variables, con frecuencias por año; D: registro de decisiones. Las tablas completas de regresión de M3 y M5 irán en un Apéndice E después de la corrida de referencia.
7. Notebook 17 con las figuras y los cuadros definitivos (creado; pendiente de ejecutar por el autor). Contiene el código de los 19 cuadros con datos de los capítulos 2 y 3 y los apéndices, probado byte por byte contra los fragmentos actuales, y genera diez figuras PDF vectoriales; copia seis PNG sin tabla exportada. Los capítulos cargan los cuadros desde `tesis/latex/cuadros/` con `\input`. Al ejecutarlo, las figuras PDF reemplazan a las PNG provisionales sin tocar el `.tex`.
8. Corrida de referencia y cuadro de esfuerzo de cómputo.
9. LaTeX completo, auditoría de cifras y etiqueta `tesis-v1`.
