---
editor_options: 
  markdown: 
    wrap: 72
---

# Modelización del consumo energético en equipos HVAC de material rodante

Análisis y modelización en R del consumo de energía auxiliar AC de una
unidad de tren, a partir de los tiempos de funcionamiento de los
componentes HVAC.

## Descripción

A partir de un mes de datos de operación real (septiembre 2019),
agregados por evento operativo (*interstation* / *stop*), se construyen
y comparan dos modelos predictivos del consumo energético [kWh]:

-   **Regresión lineal múltiple** — interpretable, con coeficientes que
    estiman la potencia media de cada componente
-   **Random Forest** — mayor precisión predictiva, menor
    interpretabilidad

## Resultados

| Modelo           | RMSE Train | RMSE Test |
|------------------|------------|-----------|
| Regresión lineal | 0.245      | 0.240     |
| Random Forest    | 0.179      | 0.211     |

El modelo lineal alcanza un R² de 0.90 e generaliza bien (RMSE train ≈
test). El Random Forest mejora la precisión a costa de explicabilidad.

## Estructura del análisis

1.  Carga y filtrado de datos (eventos \> 600 s y mantenimiento
    eliminados)
2.  Comparativa de consumos por tipo de evento (test de Wilcoxon + curva
    ROC)
3.  Modelo de regresión lineal entrenado con la primera quincena
4.  Diagnóstico del modelo: residuos, outliers, estratificación por
    evento y unidad de tren
5.  Validación con la segunda quincena
6.  Comparativa con Random Forest

## Tecnologías

-   R
-   Librerías: `dplyr`, `ggplot2`, `lubridate`, `nortest`, `pROC`,
    `randomForest`

## Nota sobre los datos

El fichero de datos (`Entregable1.RData`) no está incluido en el
repositorio. El notebook se comparte únicamente como referencia del
análisis.
