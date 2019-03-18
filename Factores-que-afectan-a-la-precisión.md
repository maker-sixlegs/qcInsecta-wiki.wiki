Es importante asegurarse de que el sistema de pesaje funciona con la mayor precisión posible, para lo que es necesario seleccionar los componentes adecuados para su aplicación, llevar a cabo una instalación correcta de los elementos, y adoptar medidas para controlar los parámetros ambientales y de otro tipo, que puedan afectar al sistema de medición.

## **1. Precisión de la celda de carga**

La selección de una celda de carga de calidad, y adaptada a nuestras necesidades es vital. La información técnica que caracteriza la precisión de una celda de carga es:

    - Non-linearity: ±0.018 porcentaje de la potencia nominal (máxima) de la celda de carga
    - Hysteresis: ±0.025 porcentaje de la potencia nominal de la celda de carga
    - Non-repeatability: ±0.01 porcentaje de la potencia nominal de la celda de carga
    - Creep (fluencia): ±0.01 porcentaje de la potencia nominal de la celda de carga en 5 minutos
    - Temperature effect on output: ±0.0008 porcentaje de la carga por grado
    - Temperature effect on zero: ±0.001 porcentaje de la potencia nominal de la celda de carga por grado 

* **Non- linearity**: 
    * Idealmente la salida del sensor es perfectamente lineal. E idealmente la calibración con dos puntos describe exactamente el comportamiento del sensor con cualquier otra carga, sin embargo en la práctica, el sensor no es perfecto, y la no linealidad describe la desviación máxima de la curva lineal. Es por esto que para una calibración alta se requiere la descripción de múltiples puntos.
    * La no linealidad es la desviación máxima de la curva de calibración de la celda de carga con respecto a una línea recta, comenzando en la carga cero y terminando en la capacidad nominal máxima de la celda. La no linealidad **mide el error de pesaje de la celda en todo su rango de funcionamiento**. En el peor de los casos, la especificación de no linealidad de ±0,018 por ciento se observa en todo el rango de la celda de carga. Cuanto menor sea el cambio de peso en su celda de carga, **menor será el error resultante** de la no linealidad.

![Calibration curve](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/calibration_curve.png)

* **Hysteresis**: 
    * Simplificando, consiste en la tendencia de un material a conservar sus propiedades posteriormente a un estímulo generado. Es decir la capacidad de la celda de identificar cuando está a su 50% de capacidad y posteriormente ponerse a prueba con el mismo elemento y que identifique que de nuevo se encuentra a su 50% de capacidad. Es importante recalcar que este **no es algo muy relevante a considerar si se está operando en el rango recomendable la celda**, pero muy importante si se llega a exceder en algún momento la sobrecarga máxima
    * Técnicamente, la histéresis es la diferencia entre dos lecturas de salida de la celda de carga para la misma carga aplicada: **una lectura obtenida aumentando la carga desde cero y la otra disminuyendo la carga desde la capacidad nominal máxima de la celda de carga**. Se determina comparándose las señales de salida para un valor de presión, primeramente obtenido por aproximación a partir de presión más baja y después por aproximación de presión más alta. Cuanto más cercanas las dos lecturas sean, más baja será la histéresis. Al igual que con la no linealidad, la especificación de histéresis de ±0,025 por ciento en el peor de los casos se observa en todo el rango de la celda de carga, y **el error causado por la histéresis disminuye con pequeños cambios de peso**. **En una aplicación como la dosificación**, en la que normalmente se necesitan mediciones de peso precisas sólo durante el llenado, se puede ignorar el error causado por la histéresis. El error de histéresis normalmente cae en un región diferente en la curva de calibración de una celda de carga que el error de no linealidad (ver gráfico). 

En ocasiones, los errores de no linealidad y de histéresis, aparecen en las especificaciones combinados en una suma algebraica, llamado una especificación de error combinada. Por otro lado, ambos errores son menos predecibles y, por lo tanto, también son manejables.

* **Non-repeatability**:
    * **La diferencia máxima entre lecturas de señales de salida para cargas de presión repetidas**, bajo carga y condiciones de ambiente idénticas, se llama repetibilidad. Cuanto más cercanas estas lecturas sean, mejor será la repetibilidad.
    * La no repetibilidad es la diferencia máxima entre las lecturas de salida de la celda de carga para cargas repetidas bajo condiciones de carga idénticas (es decir, ya sea aumentando la carga desde cero o disminuyendo la carga desde la capacidad nominal máxima de la celda de carga), e idénticas condiciones ambientales. La especificación de no repetibilidad es de ±0.01 por ciento sobre el rango completo de la celda de carga. La no repetibilidad puede afectar la medición del peso en cualquier aplicación de pesaje. Este error no puede ser corregido. **Puede determinar la especificación de no repetibilidad en el peor de los casos añadiendo el error de no repetibilidad al error combinado de la celda de carga**.

* **Creep**: La fluencia es el cambio en la salida de la celda de carga a lo largo del tiempo cuando una carga permanece en la celda durante mucho tiempo. La fluencia y la recuperación de la fluencia hacen referencia también al tiempo que tarda una celda de carga en asentarse en el valor real después de que se realizan grandes cambios en la carga. En un ciclo de llenado de 2 a 3 minutos, el fluencia no es un problema significativo. **Está relacionado con la calidad, el tipo de sensor y su capacidad de carga**. Este factor aparece ampliamente discutido en proyectos maker en los que se monitorea el peso de una colmena durante semanas (con cambios de hasta 3 Kg por semana). Para mitigar este error:
    * Seleccionar el tipo de sensor apropiado.
    * Considerar el peso mínimo y máximo de la carga, para seleccionar la capacidad adecuada.
    * Es conveniente revisar los sensores, y volver a calibrarlos, de forma periódica.
![Fluencia (https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/)](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/recovery-partial.png)

* **Temperatura**: Las celdas de carga de calidad están compensadas ante los errores de pesaje que puedan causar las diferencias de temperatura. Este error es significativo cuando el dispositivo de pesaje está sujeto a grandes cambios de temperatura, en cortos periodos de tiempo (incluso a lo largo de 24 horas), de modo que afecta a la sensibilidad de la celda de carga. Este error puede eliminarse de tres modos:
    1. Emplear celdas de carga idénticas a las que se someten a la fuerza, pero con las celdas colocadas sin ser afectadas por la fuerza a medir, de modo que por medio de las celdas se puede conocer cuál es la fuerza neta aplicada.
    2. Realizando la tara a cero de la balanza cada vez que vaya a iniciarse un pesaje, de modo que la sensibilidad de la celda de carga se restablezca, bajo las condiciones de temperatura actuales.
    3. Corrigiendo por software la variación provocada por la temperatura (imprescindible en sistemas que mantienen el peso durante horas).

    - Las celdas de carga de mayor calidad anulan los efectos de la temperatura mediante dos técnicas. Al **ajustar la velocidad de expansión de la galga extensométrica** a la velocidad de expansión del metal sobre el que está montada, se puede evitar una tensión excesiva en las galgas a medida que la celda de carga se calienta y se enfría. El método más importante de compensación de temperatura consiste en **utilizar múltiples galgas extensométricas**, que responden al cambio de temperatura con el mismo cambio de resistencia. Algunos diseños de celdas de carga utilizan medidores que nunca están sujetos a ninguna fuerza, sino que sólo sirven para contrarrestar los efectos de la temperatura en los medidores que miden la fuerza. La mayoría de los diseños utilizan 4 galgas extensométricas, algunas en compresión y otras bajo tensión, lo que maximiza la sensibilidad de la celdas de carga y cancela automáticamente el efecto de la temperatura.
    * Algunas fichas técnicas pueden indicar también la temperatura de funcionamiento, la temperatura compensada (el rango de temperaturas en el que se compensa la celda de carga para mantener la medición y el equilibrio dentro de los límites especificados), y el efecto de la temperatura sobre Span (span o salida nominal; Este valor es el cambio de producción debido a un cambio de 1°C de temperatura sobre el ambiente).
    * En la siguiente gráfica puede observarse cómo este error puede manifestarse con la celda de carga sin peso:
![Gráfico mostrando la variación de medición por cambios en las condiciones ambientales (](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/temperatura.png)

- **Considerando el tiempo de respuesta de la celda de carga**

El tiempo de respuesta de la celda de carga es otro factor a considerar para algunas aplicaciones. La celda de carga típica se comporta como un resorte rígido que oscila, por lo que para lograr una lectura precisa del peso, la celda de carga debe asentarse, es decir, dejar de oscilar, **en menos tiempo que el período de pesaje requerido**. Mientras que el tiempo de respuesta de la celda de carga típicamente no es importante para una aplicación de dosificación, **una máquina llenadora rotativa o de control de alta velocidad requiere celdas de carga de respuesta rápida**. Estas celdas de carga amortiguan su propia frecuencia de oscilación natural cuando se les aplica una carga. Sin embargo, las celdas de carga no rechazan las vibraciones que se les aplican desde fuentes externas, como los equipos cercanos, por lo que es necesario aislar la carga.

## **2. Factores relativos a la carga**

* Debemos asegurarnos que la carga que se aplica a cada celda de carga se lleva a cabo según las especificaciones del fabricante. Una carga mal aplicada que por ejemplo, genera torsión, provoca que las celdas envíen un cambio de señal proporcional a la torsión, y no al peso de la carga.

* Para un pesaje preciso, las celdas de carga deben soportar por sí solas todo el peso a medir, independientemente de las conexiones rígidas, o las varillas de control que puedan emplearse para evitar el balanceo o la inclinación de la carga.

* En un diseño con un conjunto de celdas de carga, cada una y sus accesorios deben estar correctamente alineados, y las celdas de carga niveladas.

* La estructura bajo las celdas deber ser lo suficientemente fuerte para soportar el peso del recipiente y de su contenido, así como el peso de otros equipos que descansan en la misma estructura, sin provocar flexión. De este modo garantizamos que los conjuntos de puntos de carga permanezcan nivelados ±0,5% a carga completa, evitando cargas laterales no deseadas en las celdas de carga, que podrían afectar a la precisión.

* Si el recipiente de pesaje tiene patas largas y delgadas, las patas se pueden separar a medida que se carga material en el recipiente. Esto provocará la aparición de cargas laterales a las celdas de carga, y puede causar un bloqueo del sistema, lo que evita que las celdas de carga detecten la carga completa. Para compensar la aparición de estas fuerzas laterales, se recomienda agregar refuerzos transversales a las patas para fortalecer la estructura y preservar su precisión de pesaje.

## **3. Fuerzas ambientales**

* La influencia del viento. En sistemas de pesaje en el exterior (como en el ejemplo de las colmenas) con varias celdas, fuertes corrientes de viento laterales afectarán a las lecturas de las celdas colocadas a favor y en contra del viento, mostrando lecturas más ligeras y pesadas, respectivamente. En estos casos se recomienda instalar celdas de mayor capacidad. En ambientes interiores, el aire provocado por sistemas de ventilación o de aire acondicionado, pueden causar desviaciones de hasta 30 gramos. En este escenario se recomienda instalar una pantalla de plexiglás.

* Carga de choque. La carga de choque se produce cuando se vierte material pesado en un sistema de pesaje, provocando fuerzas mayor que la capacidad nominal del sistema y dañando el sistema. Usualmente se tiende a emplear celdas con una mayor capacidad de carga, para compensar esta carga de choque. Sin embargo, esta estrategia afectará directamente a la resolución del sistema, es decir, al incremento de peso más pequeño que el sistema puede pesar. Controlar el flujo de material hacia el sistema de pesaje a través de un alimentador o por ejemplo, una tolva, puede evitar este tipo de daños.

* Vibraciones. Las celdas de carga pueden interpretar las vibraciones de fuentes cercanas al sistema de pesaje, como ruido mecánico que pueden sumar al peso del material. Se compensa aislando el sistema de pesaje tanto como sea posible, o corrigiendo sus efectos a través del software.

* Cambios de temperatura. Como se contempla en la sección de parámetros y calibración, el sistema de pesaje está expuesto a grandes cambios de temperatura, se recomienda instalar celdas de carga y accesorios de montaje que puedan manejar los efectos que la expansión y contracción puedan provocar en la celda de carga.

* Diferencias de presión. Una diferencia de presión puede crear errores de pesaje al aplicar fuerzas no deseadas. Una diferencia de presión puede ocurrir, por ejemplo, cuando se instala un recipiente de pesaje entre un piso de planta presurizado y otro piso a presión ambiente. Para minimizar los errores de pesaje, es preciso calibrar las celdas de carga al nivel de presión constante del piso presurizado. Si la presurización no es constante, es preferible instalar el recipiente de pesaje en otro lugar. Otra forma de presión diferencial se crea en un recipiente de pesaje sin ventilación: Cuando el material fluye rápidamente a un recipiente de pesaje cerrado, desplaza un volumen de aire igual al volumen del material. Si el aire no puede escapar del recipiente a través de un respiradero, las conexiones flexibles que conectan la entrada de material y la tubería de salida al recipiente de pesaje se expandirá a medida que el aire no desplazado se inunde en él, y esta expansión aplicará fuerzas laterales a las celdas de carga, creando errores de pesaje.  Para prevenir este problema, se recomienda ventilar adecuadamente el recipiente de pesaje.

## **4. Interferencia con la transmisión de la señal**

Además de asegurar que las celdas de carga sólo miden el peso deseado, es igualmente importante asegurarse de que el controlador de peso sólo mide la señal eléctrica de la celda de carga. La interferencia de radiofrecuencia (RFI), interferencia electromecánica (EMI), humedad y temperatura pueden interferir con esta señal eléctrica.

* **RFI y EMI**
    * Así como la vibración es ruido mecánico (es decir, interferencia) a una celda de carga, RFI y EMI se catalogan como ruido eléctrico a la señal de la celda de carga enviada desde las celdas al controlador de pesaje. Las fuentes RFI y EMI incluyen relámpagos, radios portátiles de dos vías, grandes líneas de energía, electricidad estática, solenoides y relés electromecánicos. Un paso importante para evitar que estas fuentes de ruido eléctrico afecten su precisión de pesaje es aislar la señal de bajo voltaje de la celda de carga (típicamente igual a una millonésima parte de una linterna de bolsillo) en un cable apantallado y, a continuación, colocar el cable en un conducto separado de los demás cables.
    * Hay que tener en cuenta que el blindaje del cable de la celda de carga también puede ser una puerta abierta para el ruido eléctrico. Para prevenir  el ruido que afecta el funcionamiento de la celda de carga, es preciso conectar a tierra correctamente el apantallamiento atándolo en un solo extremo a una tierra verdadera, para evitar que el apantallamiento forme un bucle de tierra.

* **Humedad** 
    * La humedad que entra en la caja de empalmes del sistema de pesaje puede penetrar por sí misma en los cables de cada celda de carga y reducir la capacitancia entre las líneas de señal. Esto provoca que las líneas de excitación de las celdas de carga (las líneas que llevan la energía eléctrica a las celdas) se acoplen con las líneas de señal (las líneas que llevan las señales de las celdas de vuelta a la caja de empalmes), creando un ruido eléctrico que puede afectar la precisión del pesaje. Para evitar esto, se puede utilizar una caja de empalmes resistente al agua con clasificación NEMA 4 y taponar los orificios no utilizados de la caja de empalmes. Si hay una humedad excesiva en el entorno, se pueden emplear también celdas de carga selladas herméticamente tanto en la zona de galgas extensométricas como en la entrada de cables. La zona de galgas extensométricas debe estar soldada. La entrada de cable, que es la más vulnerable a la humedad porque la humedad puede absorberse a través del cable, debe tener una conexión soldada que incluya un cabezal hermético de vidrio a metal.

* **Temperatura**
    * Un conducto que contenga el cableado de la celda de carga que está sujeto a grandes cambios de temperatura, o con una distancia de más de 15 metros desde la caja de empalmes hasta el controlador de pesaje (el transmisor), puede verse afectado por las fluctuaciones de temperatura, que causan cambios de resistencia del cable. Esto puede causar cambios en la excitación, provocando a su vez causando cambios en la señal de la celda de carga. Para evitar estos problemas de temperatura, es preferible emplear un cable de celda de carga de seis hilos, que permite al transmisor realizar lecturas ratiométricas de la señal de la celda de carga que ignoran los cambios inducidos por el cambio de excitación.

## **5. Instrumentación y control**

Gracias a las indicaciones que hemos obtenido en las cuatro secciones anteriores, podremos asegurarnos que la señal de la celda de carga llegará al transmisor de la forma más limpia posible. Pero lo más probable es que la señal no esté totalmente limpia. ¿Por qué? Porque la celda de carga transmite una señal que representa una fuerza mecánica, y la vibración es una fuerza mecánica. De igual modo, el transmisor mide una señal eléctrica, y tanto RFI como EMI son señales eléctricas. Para ayudar a limpiar estas señales, será preciso seleccionar un transmisor que ayude a limpiar las señales de peso, y mejore la precisión del pesaje.

- **Cómo funciona un transmisor capaz de limpiar la señal de pesaje**

Veamos cómo un transmisor puede limpiar la señal de peso de una celda de carga. Contemplemos el caso de, por ejemplo, una señal proveniente de una tolva de pesaje típica. Teóricamente, la señal de pesaje se incrementará suavemente a medida que el material entre en la tolva. En realidad, la señal puede oscilar lentamente, debido a la oscilación y al balanceo de la tolva, o por la entrada del material en forma de pulsos, por culpa de un sinfín mal instalado. Vibraciones mecánicas, por ejemplo, de un agitador de tolva o de un equipo de proceso cercano, o ruido eléctrico, por ejemplo, de líneas eléctricas de gran tamaño cerca, también puede causar un rápido temblor en la señal.

Sin en cambio hacemos pasar la señal por un transmisor equipado con un filtro analógico low-pass (normalmente de 5 a 20 hertzios), el filtro eliminará las fluctuaciones aleatorias, proporcionando un promedio analógico, y una señal mejor compensado. Si al transmisor incluye un convertidor analógico-digital de doble pendiente (dual-slope), ayudará a promediar digitalmente otras fluctuaciones de señales aleatorias. Una vez que el transmisor digitaliza la señal, puede promediar las lecturas para suavizar las oscilaciones y producir una señal representativa.

Este promedio digital es especialmente útil para promediar de 1 a 250 lecturas por ciclo de pesaje (un valor que puede indicarse en la programación del software), cuando el sistema de pesaje está configurado para tomar lecturas de peso en incrementos de una unidad (por ejemplo, en incrementos de 1 kilo en lugar de incrementos de 5 kilo en un sistema con un rango de 200 kilos). En algunas aplicaciones, es posible que tengamos que utilizar un transmisor que también proporciona algoritmos que eliminan automáticamente los efectos de las fluctuaciones de la señal de hasta 0,25 hertzios.

- **Requisitos del transmisor**

El controlador de pesaje requiere varias otras características para asegurar la precisión durante el pesaje.
**El transmisor debe tener un convertidor analógico-digital** que pueda sincronizarse con una frecuencia de línea de 60 hercios para evitar el problema del "zumbido de 60 hercios" causado por el ruido de las líneas eléctricas y los equipos de 60 hercios.
**Los componentes internos del controlador deben proporcionar un blindaje de señal analógica** adecuado para aislar la señal de interferencias no deseadas. La circuitería analógica del transmisor también debe tener componentes eléctricos de alto grado para procesar con precisión las señales de peso de bajo voltaje de las celdas de carga.
Por último, **consideraremos tres especificaciones clave del transmisor** de peso para asegurarse de que el sistema de pesaje es preciso:

    - No linealidad: ±0,01 por ciento del rango (es decir, el rango operativo seleccionado del sistema de pesaje).
    - Efecto de la temperatura en cero: ±0,0027 por ciento de margen por grado Fahrenheit.
    - Efecto de la temperatura en la salida: ±0,0027 por ciento de margen por grado Fahrenheit.

Al igual que con una celda de carga, los efectos de no linealidad en el controlador de pesaje son insignificantes para pequeños cambios de peso. También se puede ignorar el efecto de la temperatura en cero si el transmisor tara antes de iniciar el ciclo de pesaje. Sin embargo, es necesario tener en cuenta cómo los efectos de la temperatura en la salida pueden afectar a la precisión del pesaje.

- **Qué precisión podemos esperar**

Podemos calcular el error de pesaje total en el peor de los casos para un ejemplo de sistema de pesaje, de tal modo que podamos ver cómo los componentes del sistema afectan a la precisión. Consideraremos el peor de los casos de error total sólo para las celdas de carga y controlador de pesaje en un sistema de dosificación de incremento de peso. 

Este sistema pesa 400 libras de material en una tolva de pesaje de 100 libras, requiriendo que las celdas de carga soportar un total de al menos 500 libras. La tolva está suspendida de tres celdas de carga, cada una de ellas con un capacidad nominal de 200 libras, lo que da como resultado una capacidad total de 600 libras. Un cambio de temperatura de 20°F también se dará entre calibraciones estacionales del sistema.

En un proceso de dosificación, sólo nos preocupan las especificaciones de los componentes del sistema de pesaje para no linealidad, no repetibilidad y efecto de la temperatura en la salida, ya que el error de no linealidad no es una preocupación, porque la dosificación es una secuencia de pesadas parciales.

Como resultado, la fórmula para calcular el error total del sistema en el peor de los casos es:

[(IT)2 + (LN)2 + (LT)2]1/2

    - IT es el efecto de la temperatura del instrumento (controlador de peso) en la salida (0.000027 x 600 libras x 20°F).
    - LN es la no repetibilidad de la celda de carga (0.0001 x 600 libras).
    - LT es el efecto de la temperatura de la celda de carga en la salida (0.000008 x 500 libras x 20°F).

En este ejemplo, el error total en el peor de los casos es de 0.34 libras (154,22 gramos). Este error lo obtendremos en el peor escenario. Un sistema de pesaje correctamente instalado obtendrá un error menor.

## **6. Ruido de datos**

La recogida de datos de la celda de carga puede convertirse también en una fuente de ruido en los datos (no ruido mecánico o eléctrico). En la recogida de datos, la tasa de ganancia y la frecuencia en la transmisión de los datos son esenciales. En general, la **tasa de ganancia** debería ser la máxima configurable (por ejemplo, 128). Esto significa que la resolución de la configuración está al máximo, y se detectará hasta el más mínimo cambio durante las pesadas. La **frecuencia en la transmisión** de los datos afectará al ruido, por lo que en el software se lleva a cabo un promedio.

Para comprender mejor cómo los datos pueden afectar al ruido, en el siguiente gráfico se muestran los datos recogidos de una celda de carga de 5 kg, a la máxima velocidad que permite un transmisor de ejemplo, 8 ms.
![https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/8ms.png)

A continuación tenemos un gráfico donde la velocidad de transmisión de datos es cada segundo. El transmisor sigue tomando muestras de datos cada 8ms, pero como le hemos dicho que sólo queremos datos cada segundo, promedia los 125 puntos de muestreo de ese segundo en un punto de datos fácil y conveniente.
![https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/1000ms.png)

Por último, pero no menos importante, tenemos la cantidad de datos que cada punto de datos en nuestro conjunto de datos de frecuencia de muestreo de 1000 ms se desvía del valor promedio de todo el conjunto de datos. Este valor ha sido convertido a gramos para mostrarnos la diferencia mínima de peso que se puede resolver con la celda de carga. En el caso más simple y menos riguroso estadísticamente, todos los puntos de los datos parecen estar dentro de +/- 0.05g del valor promedio. Esto significa que si se comparan sólo dos puntos de datos en ausencia de estadísticas, no se podría determinar si son diferentes a menos que la diferencia sea mayor de 0,1 g a la velocidad de datos de 1000 ms. Una décima parte de un gramo es bastante precisa dado que la gama completa de nuestra celda de carga elegida es de 5 kg. **¡Esto significa que la resolución teórica mínima de la celda de carga de 5 kg con puntos de datos tomados cada 1000ms, como porcentaje del rango completo, es de sólo 0,002%!**
![https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/dev.png)

Por supuesto, para obtener más precisión, **es posible que sea necesario tomar datos con mayor frecuencia**. Otra opción para obtener una menor diferencia resoluble de peso, **es emplear una celda de carga con una carga máxima más baja**. Esto será posible siempre y cuando no nos importe sacrificar la capacidad de medir cargas más pesadas. Si no puede sacrificar la capacidad de medir cargas más pesadas, y tomarse más tiempo para resolver diferencias no es una opción, entonces nos queda la opción de **adquirir una celda de carga más avanzada**. La principal desventaja de esto es que los vendedores que los venden, como Omega, a menudo cobran más de 1000 € por estos productos.

## **7. Instalación del sensor**

En [Geek4Bee](http://www.geek4bee.com/index.php/instructions/colony-monitoring/14-transmitter-weight-sensor-adjustment?showall=&start=1) se explica a la perfección que existen varias opciones para ajustar los sensores de peso y la plataforma de pesaje. Cada una de las opciones difiere en la orientación y ubicación del sensor con respecto al centro de masa y cada opción, supone un escenario diferente entre los costos de implementación y la precisión de la medición. Incluye además una extensa tabla con los pros y contras de las siguientes opciones de configuración:

![Scale Sensor Adjustment](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/ScaleSensorAdjustment.jpg)

En el [wiki de DFROBOT](https://www.dfrobot.com/wiki/index.php/Weight_Sensor_Module_V1), se muestra una configuración más clara:
![Configuración para celda de carga](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/load_cell.jpg)


## **Una última advertencia**

Lograr este tipo de precisión de pesaje significa considerar muchos factores, tanto mecánicos como operativos, que pueden afectar a nuestro sistema de pesaje. La elección de componentes de calidad especialmente adaptados a nuestra aplicación contribuirá en gran medida a garantizar que el sistema proporcione la precisión que necesitamos.

Estos componentes suelen tener unas especificaciones impresionantes en el peor de los casos, y su rendimiento real suele ser mejor que la especificación que indican. Como regla general, **seleccionaremos celdas de carga y un transmisor con precisiones 10 veces mejores que la precisión deseada del sistema**. Debemos prestar mucha atención a cómo **instalar y operar el sistema para evitar que las fuerzas mecánicas y el ruido eléctrico reduzcan la precisión del pesaje**.

***
Capítulos relacionados:
- [Metrología](https://github.com/maker-sixlegs/qcInsecta-wiki/wiki/Metrología)
- [El transmisor de la celda de carga](https://github.com/maker-sixlegs/qcInsecta-wiki/wiki/El-transmisor-de-celda-de-carga)
