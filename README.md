# FORM-IC-01 - Microservicios en Paddle Billing

**Autor:** Diego Jose Giraldo Cagua

Investigación individual sobre la migración de suscripciones desde el monolito Paddle Classic hacia los microservicios de Paddle Billing. El informe incluye el análisis del caso, su aplicación al proyecto de revisión vehicular, las referencias y las evidencias de autoría.

## Compilación en Overleaf

El PDF del informe se compiló en Overleaf con **pdfLaTeX**. La estructura del proyecto utilizado fue la siguiente.

```text
main.tex
referencias.bib
paddle-fuente-anotada.png
```

1. En GitHub, descarga `informe.tex` y súbelo a Overleaf con el nombre `main.tex`.
2. Sube `referencias.bib` y la captura de `evidencias/paddle-fuente-anotada.png` a la raíz del proyecto de Overleaf. La ruta en `\includegraphics` debe ser `paddle-fuente-anotada.png`.
3. En la configuración del proyecto, selecciona **pdfLaTeX** como compilador y **main.tex** como documento principal. Pulsa **Recompilar**. Overleaf ejecuta automáticamente Biber y las pasadas de LaTeX necesarias para resolver las citas.

[Configuración del documento principal en Overleaf](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)

## Compilación local desde GitHub

El archivo principal en GitHub es `informe.tex`. Mantén la captura en `evidencias/paddle-fuente-anotada.png` y comprueba que `\includegraphics` apunte a esa ruta. Ejecuta estos comandos desde la raíz del repositorio.

```sh
pdflatex informe.tex
biber informe
pdflatex informe.tex
pdflatex informe.tex
```

La compilación genera `informe.pdf`. Se requiere una distribución TeX con pdfLaTeX, Biber y los paquetes `fontenc`, `babel` con soporte para español, `geometry`, `graphicx`, `biblatex`, `biblatex-ieee` y `hyperref`.

## PDF para el SGA

`Portada.pdf` es el documento de una página con los datos del estudiante y la URL del repositorio. El informe completo y sus archivos fuente se consultan en GitHub.
