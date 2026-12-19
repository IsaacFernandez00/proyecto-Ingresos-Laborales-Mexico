# Tablas de resultados econométricos — ENOE

Estas tablas reproducen los resultados numéricos incluidos en el reporte del proyecto.

## 1. Coeficientes y retornos laborales

| Variable analizada | Coeficiente (β) | Error estándar robusto | p-value | Efecto neto (%) | Intervalo de confianza (95%) |
|---|---:|---:|---:|---:|---:|
| Escolaridad (años) | 0.025141 | 0.000926 | 2.2023e-162 | 2.55% | [2.36%, 2.73%] |
| Género (hombre vs. mujer) | 0.082304 | 0.003890 | 2.3464e-99 | 8.58% | [7.75%, 9.41%] |
| Experiencia laboral | 0.021919 | 0.000493 | 0.0000e+00 | 2.22% | [2.12%, 2.31%] |
| Experiencia laboral cuadrática | -0.000425 | 0.000011 | 0.0000e+00 | -0.04% | [-0.04%, -0.04%] |

## 2. Indicadores generales del modelo

| Indicador | Resultado |
|---|---:|
| Número de observaciones | 109,294 |
| R-cuadrado (R²) | 0.1320 |
| R-cuadrado ajustado | 0.1317 |
| Estadístico F global | 351.97 |
| p-value de la prueba F | 0.0000e+00 |
| Errores estándar | Robustos HC1 |

## 3. Verificación cruzada del coeficiente de escolaridad

| Procedimiento | Coeficiente |
|---|---:|
| Statsmodels | 0.02514085 |
| Cálculo matricial con NumPy | 0.02514085 |
| Discrepancia absoluta | 5.4019289042e-15 |

> **Nota:** `0.0000e+00` es la representación numérica redondeada que aparece en la salida del programa; no debe interpretarse como un p-value literalmente igual a cero. Para reportes académicos puede expresarse como `p-value < 0.001` cuando corresponda.

## Archivos CSV

- `tabla_coeficientes_ENOE.csv`: coeficientes, errores estándar robustos, p-values, efectos netos e intervalos de confianza.
- `metricas_modelo_ENOE.csv`: tamaño de muestra e indicadores generales de ajuste.

## Nota de reproducción

Los valores se transcribieron del reporte del proyecto. Antes de una entrega definitiva, conviene contrastar los intervalos de confianza y los efectos porcentuales con la salida completa del modelo econométrico.
