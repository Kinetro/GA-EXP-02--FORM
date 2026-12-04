# GA-EXP-02 - FORM

Coevaluación individual de exposiciones — Aplicaciones Distribuidas (ISR-701).

## Estado

Estructura provisional. Pendiente incorporar la plantilla oficial del SGA, los datos de la sesión y las evaluaciones propias. No es una entrega final.

## Compilación

Requiere XeLaTeX para el informe y pdfLaTeX para la carátula (TeX Live o MiKTeX), los paquetes babel con español, fontspec, geometry, array, tabularx, graphicx, newtxtext y hyperref, y la fuente Times New Roman o TeX Gyre Termes para el informe. La carátula reutiliza el formato institucional de FORM-IC-01 y su logotipo local.

```bash
git clone https://github.com/Kinetro/GA-EXP-02--FORM.git
cd GA-EXP-02--FORM
xelatex -halt-on-error informe.tex
xelatex -halt-on-error informe.tex
pdflatex -halt-on-error caratula.tex
pdflatex -halt-on-error caratula.tex
```

El documento principal es `informe.tex`. `equipo.tex` es un esquema provisional para copiar y completar por cada equipo observado; no se compila por separado. Adaptar el procedimiento si la plantilla oficial exige otro compilador o dependencias.

## Entrega

- Informe LaTeX y PDF compilado en el repositorio público.
- Una sección por equipo observado, excepto el propio.
- Fotografías legibles de las hojas manuscritas en `hojas_campo/`.
- Declaración de IA según el uso real.
- En el SGA, únicamente la carátula PDF de una página con la URL completa en una línea.

La evidencia, los niveles y la retroalimentación corresponden al evaluador y deben proceder de sus observaciones durante la sesión.
