# FDS-2026-2-4870 · TB2 – Creación de conocimiento a partir de tendencias de YouTube (Canadá)

## Objetivo del proyecto
Apoyar a una empresa de marketing digital con un análisis de los videos en tendencia de Canadá (CA), siguiendo la metodología CRISP-DM. El trabajo describe qué categorías, canales y periodos dominan la lista de tendencia, cuantifica la interacción por video y evalúa si las vistas pueden estimarse con las variables disponibles.

## Integrantes
- Mesías Huatuco, Adrián Ricardo (u202421946): partes 2 y 5 (negocio y modelado)
- Gonzales Rios, Omar Estefano (u202423014): partes 4 y 6 (requerimientos y conclusiones)
- Calampa Bardales, Jhoyner Arnold (u202117290): partes 1 y 3 (roles y preparación de datos)

Sección 4870 · Grupo 1 · Equipo de Trabajo #1.

## Conjunto de datos
- Fuente: Trending YouTube Video Statistics, archivo modificado para el curso. Descarga: https://drive.google.com/file/d/1tM5qFHIW-8fsodvVUi2Tpz20LNL4Yo86/view
- País: Canadá. Archivos: `data/CAvideos_cc50_202101.csv` (registros de tendencia) y `data/CA_category_id.json` (categorías).
- Periodo observado: 14/11/2017 a 14/06/2018.
- Tamaño: 40.881 registros (una fila = un video en una fecha de tendencia) y 24.427 videos únicos.
- Columnas `state`, `lat`, `lon` y `geometry` son simuladas (asignadas al azar) y no se usan para conclusiones geográficas.
- Archivo preparado: `data/CA_preparado.csv`, generado por el notebook.
- Informe completo en PDF: `upc-2026-02-4870-1-tf.pdf`.

## Estructura del repositorio
```
data/   conjunto original y archivo preparado
code/   notebook de Python (upc-2026-02-4870-1-trabajo_final.ipynb)
README.md
```

## Cómo reproducir el análisis
1. Instalar Python 3 con pandas, numpy, matplotlib, seaborn y scikit-learn.
2. Colocar los archivos originales en `data/`.
3. Ejecutar el notebook completo desde la carpeta `code/` (las rutas son relativas).

## Conclusiones
- Entertainment concentra el 32,9 % de los registros, pero Music genera la mayor interacción por video (118.223 likes en promedio).
- La permanencia en tendencia es breve: el 59,4 % de los videos aparece un solo día.
- Vistas y comentarios tienen una asociación positiva fuerte (Pearson de 0,75 en escala logarítmica). Es una asociación, no una causalidad.
- Un modelo con metadatos al entrar en tendencia no mejora el promedio (R² = 0,003). Un modelo con likes, dislikes y comentarios del mismo registro alcanza R² = 0,835, pero es una estimación y no un pronóstico.

## Limitaciones
Los resultados describen solo Canadá entre noviembre de 2017 y junio de 2018, y solo los videos que llegaron a la lista de tendencia. No deben extrapolarse a otros países o periodos.

## Licencia
- Código (notebook): MIT License.
- Informe y presentación: Creative Commons Atribución 4.0 Internacional (CC BY 4.0).
- Datos: sujetos a los términos de uso del archivo entregado por el curso.
