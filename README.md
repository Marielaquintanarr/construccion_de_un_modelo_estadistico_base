**Regresión Lineal Sencilla en Python**
---

Este programa implementa un modelo de regresión lineal simple en Python para analizar la relación entre los puntos promedio de ranking de una jugadora de tenis y la cantidad de torneos distintos que ha ganado.

**¿Cómo funciona?**
---
1. Se importa el dataset tennis_matches.csv.
2. Se agrupan los registros por jugadora.

Se calcula:
x: el promedio de puntos de ranking (winner_rank_points).
y: el número de torneos distintos ganados (tourney_id).

Se eliminan los registros con valores nulos.

Modelo estadístico
Se ajusta una recta de mejor ajuste con la fórmula:
y = mx+b
donde:
m = pendiente de la recta.
b = punto de intersección en el eje y.

Se generan gráficas:
Relación lineal entre ranking y torneos.
Distribución de los residuos.
