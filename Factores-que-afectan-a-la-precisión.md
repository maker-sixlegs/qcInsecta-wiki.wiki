Es importante asegurarse de que el sistema de pesaje funciona con la mayor precisión posible, para lo que es necesario seleccionar los componentes adecuados para su aplicación, llevar a cabo una instalación correcta de los elementos, y adoptar medidas para controlar los parámetros ambientales y de otro tipo, que puedan afectar al sistema de medición.

**1. Precisión de la célula de carga**

La selección de una célula de carga de calidad, y adaptada a nuestras necesidades es vital. La información técnica que caracteriza la precisión de una célula de carga es:

    - Non-linearity: ±0.018 porcentaje de la potencia nominal (máxima) de la célula de carga
    - Hysteresis: ±0.025 porcentaje de la potencia nominal de la célula de carga
    - Non-repeatability: ±0.01 porcentaje de la potencia nominal de la célula de carga
    - Creep (fluencia): ±0.01 porcentaje de la potencia nominal de la célula de carga en 5 minutos
    - Temperature effect on output: ±0.0008 porcentaje de la carga por grado
    - Temperature effect on zero: ±0.001 porcentaje de la potencia nominal de la célula de carga por grado 

* **Non- linearity**: 
    * Idealmente la salida del sensor es perfectamente lineal. E idealmente la calibración con dos puntos describe exactamente el comportamiento del sensor con cualquier otra carga, sin embargo en la práctica, el sensor no es perfecto, y la no linealidad describe la desviación máxima de la curva lineal. Es por esto que para una calibración alta se requiere la descripción de múltiples puntos.
    * La no linealidad es la desviación máxima de la curva de calibración de la celda de carga con respecto a una línea recta, comenzando en la carga cero y terminando en la capacidad nominal máxima de la celda. La no linealidad **mide el error de pesaje de la celda en todo su rango de funcionamiento**. En el peor de los casos, la especificación de no linealidad de ±0,018 por ciento se observa en todo el rango de la celda de carga. Cuanto menor sea el cambio de peso en su celda de carga, **menor será el error resultante** de la no linealidad.

![Calibration curve](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/calibration_curve.png)

* **Hysteresis**: 
    * Simplificando, consiste en la tendencia de un material a conservar sus propiedades posteriormente a un estímulo generado. Es decir la capacidad de la celda de identificar cuando está a su 50% de capacidad y posteriormente ponerse a prueba con el mismo elemento y que identifique que de nuevo se encuentra a su 50% de capacidad. Es importante recalcar que este **no es algo muy relevante a considerar si se está operando en el rango recomendable la celda**, pero muy importante si se llega a exceder en algún momento la sobrecarga máxima
    * Técnicamente, la histéresis es la diferencia entre dos lecturas de salida de la celda de carga para la misma carga aplicada: **una lectura obtenida aumentando la carga desde cero y la otra disminuyendo la carga desde la capacidad nominal máxima de la celda de carga**. Se determina comparándose las señales de salida para un valor de presión, primeramente obtenido por aproximación a partir de presión más baja y después por aproximación de presión más alta. Cuanto más cercanas las dos lecturas sean, más baja será la histéresis. Al igual que con la no linealidad, la especificación de histéresis de ±0,025 por ciento en el peor de los casos se observa en todo el rango de la celda de carga, y **el error causado por la histéresis disminuye con pequeños cambios de peso**. **En una aplicación como la dosificación**, en la que normalmente se necesitan mediciones de peso precisas sólo durante el llenado, se puede ignorar el error causado por la histéresis. El error de histéresis normalmente cae en un región diferente en la curva de calibración de una célula de carga que el error de no linealidad (ver gráfico). 

En ocasiones, los errores de no linealidad y de histéresis, aparecen en las especificaciones combinados en una suma algebraica, llamado una especificación de error combinada. Por otro lado, ambos errores son menos predecibles y, por lo tanto, también son manejables.

* **Non-repeatability**:
    * La diferencia máxima entre lecturas de señales de salida para cargas de presión repetidas, bajo carga y condiciones de ambiente idénticas, se llama repetibilidad. Cuanto más cercanas estas lecturas sean, mejor será la repetibilidad.
    * La no repetibilidad es la diferencia máxima entre las lecturas de salida de la celda de carga para cargas repetidas bajo condiciones de carga idénticas (es decir, ya sea aumentando la carga desde cero o disminuyendo la carga desde la capacidad nominal máxima de la celda de carga), e idénticas condiciones ambientales. La especificación de no repetibilidad es de ±0.01 por ciento sobre el rango completo de la celda de carga. La no repetibilidad puede afectar la medición del peso en cualquier aplicación de pesaje. Este error no puede ser corregido. **Puede determinar la especificación de no repetibilidad en el peor de los casos añadiendo el error de no repetibilidad al error combinado de la célula de carga**.




