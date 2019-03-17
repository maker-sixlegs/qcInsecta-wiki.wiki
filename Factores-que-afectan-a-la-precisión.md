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
    * **La diferencia máxima entre lecturas de señales de salida para cargas de presión repetidas**, bajo carga y condiciones de ambiente idénticas, se llama repetibilidad. Cuanto más cercanas estas lecturas sean, mejor será la repetibilidad.
    * La no repetibilidad es la diferencia máxima entre las lecturas de salida de la celda de carga para cargas repetidas bajo condiciones de carga idénticas (es decir, ya sea aumentando la carga desde cero o disminuyendo la carga desde la capacidad nominal máxima de la celda de carga), e idénticas condiciones ambientales. La especificación de no repetibilidad es de ±0.01 por ciento sobre el rango completo de la celda de carga. La no repetibilidad puede afectar la medición del peso en cualquier aplicación de pesaje. Este error no puede ser corregido. **Puede determinar la especificación de no repetibilidad en el peor de los casos añadiendo el error de no repetibilidad al error combinado de la célula de carga**.

* **Creep**: La fluencia es el cambio en la salida de la célula de carga a lo largo del tiempo cuando una carga permanece en la célula durante mucho tiempo. En un ciclo de llenado de 2 a 3 minutos, el fluencia no es un problema significativo. **Está relacionado con la calidad, el tipo de sensor y su capacidad de carga**. Este factor aparece ampliamente discutido en proyectos maker en los que se monitorea el peso de una colmena durante semanas (con cambios de hasta 3 Kg por semana). Para mitigar este error:
    * Seleccionar el tipo de sensor apropiado.
    * Considerar el peso mínimo y máximo de la carga, para seleccionar la capacidad adecuada.
    * Es conveniente revisar los sensores, y volver a calibrarlos, de forma periódica.

* **Temperatura**: Las celdas de carga de calidad están compensadas ante los errores de pesaje que puedan causar las diferencias de temperatura. Este error es significativo cuando el dispositivo de pesaje está sujeto a grandes cambios de temperatura, en cortos periodos de tiempo (incluso a lo largo de 24 horas), de modo que afecta a la sensibilidad de la celda de carga. Este error puede eliminarse de tres modos:
    1. Emplear celdas de carga idénticas a las que se someten a la fuerza, pero con las celdas colocadas sin ser afectadas por la fuerza a medir, de modo que por medio de las celdas se puede conocer cuál es la fuerza neta aplicada.
    2. Realizando la tara a cero de la balanza cada vez que vaya a iniciarse un pesaje, de modo que la sensibilidad de la celda de carga se restablezca, bajo las condiciones de temperatura actuales.
    3. Corrigiendo por software la variación provocada por la temperatura (imprescindible en sistemas que mantienen el peso durante horas).
    * Algunas fichas técnicas pueden indicar también la temperatura de funcionamiento, la temperatura compensada (el rango de temperaturas en el que se compensa la celda de carga para mantener la medición y el equilibrio dentro de los límites especificados), y el efecto de la temperatura sobre Span (span o salida nominal; Este valor es el cambio de producción debido a un cambio de 1°C de temperatura sobre el ambiente).
    * En la siguiente gráfica puede observarse cómo este error puede manifestarse con la celda de carga sin peso:
![Gráfico mostrando la variación de medición por cambios en las condiciones ambientales (](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/temperatura.png)





















Considerando el tiempo de respuesta de su célula de carga
El tiempo de respuesta de la celda de carga es otro factor a considerar para algunas aplicaciones. La celda de carga típica se comporta como un resorte rígido que oscila, por lo que para lograr una lectura precisa del peso, la celda de carga debe asentarse, es decir, dejar de oscilar, en menos tiempo que el período de pesaje requerido. Mientras que el tiempo de respuesta de la celda de carga típicamente no es importante para una aplicación de dosificación, una máquina llenadora rotativa o de control de alta velocidad requiere celdas de carga de respuesta rápida. Estas celdas de carga amortiguan su propia frecuencia de oscilación natural cuando se les aplica una carga. Sin embargo, las celdas de carga no rechazan las vibraciones que se les aplican desde fuentes externas, como los equipos cercanos, por lo que es necesario aislar la carga.









