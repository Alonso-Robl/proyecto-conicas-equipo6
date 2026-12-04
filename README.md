# Atlas de cónicas rotadas: equipo 6

Proyecto integrador de Geometría Analítica y Taller de Cómputo.

**Sitio publicado:** https://alonso-robl.github.io/proyecto-conicas-equipo6/

## Cónica asignada

$$4x^2 + 4xy + y^2 + \sqrt{5}\,x - 1 = 0$$

Es una parábola rotada. El sitio la clasifica, elimina el término $xy$ con una rotación de ejes, obtiene su forma canónica y sus elementos, la visualiza en 2D y 3D, comprueba su definición como lugar geométrico y estima un área con el método de Monte Carlo.

## Integrantes

- Alonso Robles
- Gonzalo Torres
- Emiliano Muñoz
- Alex Roque

## Contenido del repositorio

- `funciones.py`: funciones del proyecto (documentadas y probadas).
- `index.qmd`, `analisis.qmd`, `visualizacion.qmd`, `simulacion.qmd`, `conclusiones.qmd`: páginas del sitio.
- `docs/`: sitio generado con Quarto, publicado en GitHub Pages.

## Cómo reproducirlo

```bash
python3 -m pip install -r requirements.txt
quarto render
```