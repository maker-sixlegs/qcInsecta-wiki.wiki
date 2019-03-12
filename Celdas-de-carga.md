## Consideraciones iniciales
- Capacidad de carga: 200 gr es suficiente
- Resolución: 0,001 gr si es posible

## Definiciones
**Una celda de carga es un transductor** capaz de convertir una fuerza aplicada, en una señal eléctrica. Este proceso se lleva a cabo a través de las galgas de la celda de carga, configuradas en un puente Wheatstone.
> El Puente de Wheatstone está conformado por cuatro resistencias, y configurado para determinar el valor de una resistencia desconocida, con las resistencias conectadas en dos conjuntos de dos resistencias. Se toman dos nodos para polarizar el puente, y los otros dos nodos para medir la diferencia de tensión

**El transmisor de celda de carga HX711** es un módulo que actúa de interfaz entre la celda de carga y el microcontrolador, que transforma la lectura analógica a digital a través de su conversor A/D interno de 24 bits. Para utilizarlo es preciso que la celda tenga 4 hilos.

## Configuraciones
La configuración será:

| Celda | Módulo HX711 | - | Módulo HX711 | Arduino |
| :---: | :----: | :----: | :----: | :----: |
| Rojo | Pin E+ | - | Pin GND | Pin GND |
| Negro | Pin E- | - | Pin DT | Pin A1 |
| Verde | Pin A- | - | Pin SCK | Pin A0 |
| Blanco | Pin A+ | - | Pin VCC | Pin 5V |

### Otras consideraciones de configuración a contemplar:
- Se pueden conectar varias celdas a un arduino, pero cada una con su transmisor, creando en el programa un objeto específico [balanza2(Pin_DOUT2, Pin_CLK2)], y calibrándolas de forma individual. Se recomienda emplear una "caja sumatoria para múltiples celdas de carga".
- Realizar la calibración con un valor cercano al valor máximo de la celda
- El HT711 tiene un pin que establece la cantidad de valores que entrega por segundo. Este pin puede estar en HIGH o LOW y entrega 10 SPS u 80 SPS (con aumento del ruido).
- Posible variación en el color de los cables: verde (E+), negro (E-), rojo (A-) y blanco (A+)
- Otro transmisor de celda de carga de 24 bits y varios canales: AD7714
- Para señales débiles, antes del ADC es necesario montar un amplificador porque los niveles de tensión son muy bajos a la salida de la celula de carga. Se puede usar por ejemplo un ina125p o un operacional de baja figura de ruido como un op71
- Tambien existen ADC con amplificador integrado, como el CS5532
- El HT711 es mejor emplearlo a 5V, porque es menos susceptible a ruido
- Problemas de velocidad de lectura en HT711: https://forum.arduino.cc/index.php?topic=236974.0
- Ficha técnica HT711: https://forum.arduino.cc/index.php?action=dlattach;topic=236974.0;attach=79627
- Información adicional de HT711: https://www.dfrobot.com/wiki/index.php/Weight_Sensor_Module_V1



- Una opción mejor al HT711 es el ADS1232 (http://www.ti.com/product/ADS1232), más documentado pero más complejo de montar
- Revisar el tema de tara en: https://github.com/bogde/HX711/issues/32
- Sobre ruidos en las mediciones: https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/
- Razones de fluctuaciones empleando HT711 (evitables tomando el promedio de varias medidas)
     - Inducción del ruido recogido por los extensómetros y los cables de conexión
     - Ruido generado en los circuitos de la placa HX711
     - Las galgas extensométricas deben incorporarse en un puente de Wheatstone para compensar los cambios de resistencia debidos a las diferencias de temperatura
- Ojo sobre la programación de la librería HT711
> The function tare() sets the OFFSET parameter to the currently measured weight. This causes function get_value() and consequently also function get_units() to return zero (see HX711.h in de code section). Therefore you should include this function in the setup section of your sketch and not in the loop section. It is advisable to average over a number of readings, for example 20: tare(20). I am not sure why, but in seems common practice to include a considerable delay (f.e. 1 second) after the call to the function tare(20).

> The function set_scale() sets the SCALE parameter to the float value between the parenthesis. Omitting a value sets SCALE = 1.0 You should set SCALE to such a value that the output from function get_units() is what you want it to be. For example: you have 1 kg on the scale and want an output in grams, then you have to set SCALE to such a value that get_units() returns 1000. Another example: you have 5 kg on the scale and want an output in kg then you have to set SCALE to such a value that get_units() returns 5. You should include this function in the setup section of your sketch and not in the loop section. Also here it is advisable to include a delay (experiment with it ).

> Finally, in de loop section, the function get_units() should give you the "clean" weight, without the need to do any further corrections. And, as you did, it is advisable to average over a number of readings: get_units(10);

- Interesante para tener en cuenta:
`In my systems I store the offset in EEPROM, and can send a serial command to tare at any time. I also have an auto-tare function in my host code that triggers when the weight (and noise level) is below a certain threshold.This compensates for drift over time and temperature, which is normal in load cells, but also accumulation of debris`


### Dudas pendientes
- ¿Cómo calibrar con un valor indicado, guardar ese valor en la eeprom, e iniciar leyéndolo?
- Tomar el peso cuando han pasado x segundos, o bien cuando el valor no ha variado en los últimos segundos
- Problemas de temperatura
     - https://github.com/bogde/HX711/issues/13
     - https://hackaday.io/project/1741-honeybee-hive-monitoring

***
Temperature Sensitivity
From the CZL635 Spec Sheet link below:

Temperature Effect on Span 2.5 g/°C
Temperature Effect on Zero 5 g/°C
From the CZL602X Spec Sheet link below:

Temperature Effect on Span 0.02%F.S/10℃
Temperature Effect on Zero 0.03%F.S/10℃
Full Scale = 50 kg 

.02% F.S/10℃
.0002 * 50 kg = .01 kg / 10℃
              = .001 kg / 1℃
              = 1 g/ 1℃
So the CZL602X are 2.5 times more stable than the CZL635

***


***
Fuentes
- https://naylampmechatronics.com/blog/25_tutorial-trasmisor-de-celda-de-carga-hx711-ba.html
- https://forum.arduino.cc