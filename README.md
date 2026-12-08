# Evolución de la precisión (K-NN y algoritmo de Wilson)

Resultados sobre el conjunto de datos optdigits.

📊 [Excel con gráficos y terminal](evolucion_precision.xlsx)

## Resultados (exactitud en %)

| Ejemplos | Sin ENN K=1 | K=3 | K=5 | Con ENN K=1 | K=3 | K=5 |
|---|---|---|---|---|---|---|
| 956 | 95.38 | 95.77 | 95.66 | 95.33 | 95.49 | 95.27 |
| 1911 | 97.11 | 97.61 | 97.55 | 97.22 | 97.50 | 97.22 |
| 3823 | 98.00 | 97.89 | 97.83 | 98.05 | 97.89 | 97.77 |

## Conclusión

El factor que más influencia tiene en la exactitud es la cantidad de ejemplos. El valor de K influye bastante poco: con las muestras pequeñas K=3 es la mejor y con la muestra completa lo es K=1.

El algoritmo de Wilson (ENN) tiene una influencia mínima: elimina aproximadamente el 2% de los ejemplos y en las muestras más pequeñas tiende a empeorar ligeramente la exactitud.

En resumen, usar la mayor cantidad de ejemplos con K=1 es la opción para lograr una mayor exactitud.

Números que más se confunden: El 8 se confunde como 1 entre 8 y 10 veces por ejecución, cuando se utiliza el algoritmo de Wilson con una muestra del 25% y k=5 se llega a confundir 14 veces. El 7 como 9, con las muestras mas grandes la confusión es pequeña pero conforme la muestra decrece la confusión es de alrededor de 5 veces por ejecución. Lo mismo pasa con el 4 como 1. A menor nivel hay confusiones entre el 8 y 9, 5 y 9 o 3 y 8.
