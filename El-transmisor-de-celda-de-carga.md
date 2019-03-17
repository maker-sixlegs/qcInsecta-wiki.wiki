
**El transmisor de celda de carga HX711 ADC** (Analog to Digital Converter) es un módulo que actúa de interfaz entre la celda de carga y el microcontrolador, que transforma la lectura analógica a digital a través de su conversor A/D interno de 24 bits. Para utilizarlo es preciso que la celda tenga 4 hilos. 

## Configuraciones
La configuración propuesta es:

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
- Para señales débiles, antes del ADC es necesario montar un amplificador porque los niveles de tensión son muy bajos a la salida de la celula de carga. Se puede usar por ejemplo un ina125p o un operacional de baja figura de ruido como un op71
- El HT711 es mejor emplearlo a 5V, porque es menos susceptible a ruido
- Problemas de velocidad de lectura en HT711: https://forum.arduino.cc/index.php?topic=236974.0
- Ficha técnica HT711: https://forum.arduino.cc/index.php?action=dlattach;topic=236974.0;attach=79627
- Información adicional de HT711: https://www.dfrobot.com/wiki/index.php/Weight_Sensor_Module_V1
- Revisar el tema de tara en: https://github.com/bogde/HX711/issues/32

- El chip HX711 ADC incluye una amplificación de 128x de la señal, pero como esto también amplifica el ruido, y sabemos que la mayoría de los ADCs de 22-24 bits tienen un límite de ruido de alrededor de 20-21 bits, dudo que la amplificación esté ayudando con la resolución

- temperature-stable resistors in a voltage divider (as long as any temperature variation is consistant, I should be able to remove it in software),

- Cada vez que se tara, se elimina el error de punto cero
- Una forma de mejorar la resolución, es simplemente reducir el rango de peso


- Sobre ruidos en las mediciones: https://phidgets.wordpress.com/2014/05/12/noise-and-drift-in-load-cells/
- Razones de fluctuaciones empleando HT711 (evitables tomando el promedio de varias medidas)
     - Inducción del ruido recogido por los extensómetros y los cables de conexión
     - Ruido generado en los circuitos de la placa HX711
     - Las galgas extensométricas deben incorporarse en un puente de Wheatstone para compensar los cambios de resistencia debidos a las diferencias de temperatura

### Otros transmisores de celda:
- El CS5532 es un ADC con amplificador integrado
- El modelo AD7714 es de 24 bits y tiene además varios canales
- Una opción mejor al HT711 es el ADS1232 (http://www.ti.com/product/ADS1232), más documentado pero más complejo de montar

***
Capítulos relacionados:
- [Factores que afectan a la precisión](https://github.com/maker-sixlegs/qcInsecta-wiki/wiki/Factores-que-afectan-a-la-precisi%C3%B3n)