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


### Dudas pendientes
- ¿Cómo calibrar con un valor indicado, guardar ese valor en la eeprom, e iniciar leyéndolo?
- Tomar el peso cuando han pasado x segundos, o bien cuando el valor no ha variado en los últimos segundos


***
Fuentes
- https://naylampmechatronics.com/blog/25_tutorial-trasmisor-de-celda-de-carga-hx711-ba.html