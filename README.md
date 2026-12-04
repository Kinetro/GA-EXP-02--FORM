# GA-EXP-02 - FORM

Coevaluación individual de exposiciones — Aplicaciones Distribuidas (ISR-701).

## Contenido

- `informe.tex`: transcripción de las cuatro hojas de campo, niveles manuscritos, cálculo de las notas y declaración de uso de IA.
- `hojas_campo/`: fotografías originales de BCM (T4), BMRZ (T6), ACMM (computación en la nube, sin código registrado) y LSZ (T7).
- `caratula.tex`: carátula institucional para el SGA.
- `imagenes/logo-uteq.jpg`: logotipo institucional.
- `equipo.tex`: esquema auxiliar de evaluación, no se compila por separado.

## Compilación

Requiere pdfLaTeX (TeX Live o MiKTeX) y los paquetes babel con español, inputenc, fontenc, newtxtext, newtxmath, geometry, array, tabularx, graphicx e hyperref.

```bash
git clone https://github.com/Kinetro/GA-EXP-02--FORM.git
cd GA-EXP-02--FORM
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error caratula.tex
pdflatex -interaction=nonstopmode -halt-on-error caratula.tex
```

Los archivos generados son `informe.pdf` y `caratula.pdf`. En el SGA se entrega únicamente la carátula de una página con la URL completa.

## Alcance

Se conservaron los niveles y las anotaciones de las cuatro hojas de campo. Las notas del informe se calculan con los pesos de la guía. No se incorporan observaciones inventadas. Queda por confirmar la cobertura de los equipos observados y la disponibilidad de la plantilla oficial del docente.
