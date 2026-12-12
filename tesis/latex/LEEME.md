# Proyecto LaTeX de la tesina

La carpeta es autocontenida: se puede comprimir y subir tal cual a Overleaf o abrir en TeXstudio.

## Estructura

| Archivo | Contenido |
| --- | --- |
| `main.tex` | Documento maestro: clase, datos de la portada y orden de los capítulos |
| `preambulo.tex` | Paquetes y estilo: tipografía, cuadros, figuras, citas APA 7 y enlaces al repositorio |
| `portada.tex` | Portada; sus datos se llenan en `main.tex` |
| `capitulos/` | Un archivo por capítulo |
| `cuadros/` | Cuadros con datos que genera el notebook 17; los capítulos los cargan con `\input` |
| `figuras/` | Figuras del documento que genera o copia el notebook 17 |
| `referencias.bib` | Bibliografía; también la usan los borradores en Markdown |
| `latexmkrc` | Configuración de `latexmk` |

## Cómo compilar

Motor: **pdfLaTeX** con **biber** para la bibliografía.

- **Con latexmk** (TeX Live o MiKTeX), desde esta carpeta:

  ```powershell
  latexmk
  ```

  El PDF queda en `build/main.pdf`. Para borrar los auxiliares: `latexmk -c`.
- **En TeXstudio:**
  - *Opciones → Configurar → Compilar*: compilador por defecto `pdfLaTeX` y bibliografía por defecto `Biber`.
  - Compila en este orden: pdfLaTeX, Biber, pdfLaTeX, pdfLaTeX.
- **En Overleaf:**
  - sube el contenido de la carpeta;
  - en *Menu*, elige el compilador `pdfLaTeX`;
  - Overleaf detecta biber solo.

## Convenciones

- **Notebooks:** se citan con `\nb{12}`, que escribe «notebook 12», o con `\nbnum{12}`, que escribe solo el número. Ambos enlazan al archivo en GitHub, en la etiqueta `tesis-v1`. Los enlaces funcionan cuando esa etiqueta exista en el repositorio.
- **Archivos del repositorio:** se citan con `\repo{ruta/archivo}`. Las bitácoras de revisión usan `\revision{1}`.
- **Cuadros:**
  - título arriba (`\caption`);
  - nota opcional y fuente abajo (`\fuentecuadro[nota]{fuente}`);
  - dentro de `threeparttable`, con filetes de `booktabs`.
- **Figuras:** título arriba y nota y fuente abajo (`\fuentefigura[nota]{fuente}`).
- **Implementación:** el recuadro `implementacion` señala qué notebooks contienen el código de cada sección.

## Cuadros y figuras: notebook 17

El `notebooks/17_figuras_y_cuadros_tesis.ipynb` produce los cuadros con datos de los capítulos 2 y 3 y de los apéndices, y las figuras:

- **Cuadros:** escribe `cuadros/*.tex` y su versión Markdown en `tesis/borrador/cuadros/`.
- **Figuras PDF:** diez figuras vectoriales en `figuras/*.pdf`, con el ancho exacto de la caja de texto. Cuando existen el PDF y el PNG con el mismo nombre, pdfLaTeX usa el PDF.
- **Copias PNG:** seis figuras sin tabla exportada (Gini, gradiente por localidad, plausibilidad, diagnóstico del notebook 13 y LOWESS) se copian desde su notebook de origen.

Para actualizarlos, ejecuta el notebook completo desde la raíz del repositorio o desde `notebooks/`, y vuelve a compilar con `latexmk -g`. La opción `-g` obliga a recompilar: sin ella, `latexmk` no nota que apareció un PDF nuevo junto a un PNG que ya usaba. El notebook tarda unos 15 segundos. Los cuadros de los capítulos 1 y 2 que no dependen de tablas exportadas (por ejemplo, el de herramientas y el de supuestos) están escritos directamente en cada capítulo.
