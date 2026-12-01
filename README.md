# aa3-examen-p3-equipo-7

Examen del Parcial III de IN1042 (Aprendizaje Automático III). Equipo 7.

**Integrantes:**
- Santiago Romo Rubio ([@SantRR](https://github.com/SantRR))
- Edgar Ivan Galvez Ortega ([@0mudkip](https://github.com/0mudkip))

**Quién hizo qué:**
- **Santiago Romo Rubio:** Problemas 1 y 2: Optuna, ONNX e INT8, la página, Q-learning y SARSA, y las respuestas.
- **Edgar Ivan Galvez Ortega:** revisión de la entrega con el cuaderno [`verificacion/verificacion.ipynb`](verificacion/verificacion.ipynb), que repite de forma independiente la revisión automática del enunciado: corre los ONNX entregados con la prueba, evalúa las tablas Q con `evaluar_cliente`, comprueba los nombres de archivos y columnas, el estudio de Optuna, los archivos de la página y que la página publicada responda. También probó la página en un iPhone con datos móviles (5G, sin wifi): las dos versiones cargan y, con los 200 latidos incluidos, dan 95.3 % de sensibilidad y 99.1 % de especificidad, lo mismo que reporta el cuaderno (capturas [1](verificacion/celular_1_modelo.png), [2](verificacion/celular_2_float32.png), [3](verificacion/celular_3_ambas.png)).

**URL de la página:** https://santrr.github.io/aa3-examen-p3-equipo-7/latidos/

| Problema | Cuaderno | Lo que eligieron |
|---|---|---|
| 1 · CardioRitmo Wearable | [`ecg/problema1_ecg.ipynb`](ecg/problema1_ecg.ipynb) | Intento 37 de Optuna (3 bloques, 4 filtros, kernel 7): 1,193 parámetros, sensibilidad 98.3 % y especificidad 99.5 % en la prueba. Al celular va la versión **float32** (9.3 KB). |
| 2 · TrasladoSeguro | [`taxi/problema2_taxi.ipynb`](taxi/problema2_taxi.ipynb) | **Q-learning con 5,000 episodios**: con lluvia entrega al 100 %, 0 maniobras ilegales y 15.82 pasos en promedio (sin lluvia, 12.6). SARSA necesitó 20,000 episodios para cumplir. |
