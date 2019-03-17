
**El transmisor de celda de carga ADC** (Analog to Digital Converter) es un módulo que actúa de interfaz entre la celda de carga y el microcontrolador, que transforma la lectura analógica a digital a través de su conversor A/D interno. Para utilizarlo es preciso que la celda tenga 4 hilos. 

En este proyecto emplearemos [el transmisor HX711](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf). Se trata de un convertidor analógico a digital de precisión de 24 bits diseñado para aplicaciones de báscula y control industrial para interactuar directamente con un sensor puente. Comparado con otros chips, el HX711 no sólo tiene una función básica, sino que también contiene alta integración, respuesta rápida, inmunidad y otras características de interés. Algunas de las más reseñables son:

* Dos canales de entrada diferencial seleccionables.
* Un sistema de reducción del ruido PGA (programmable gain amplifier),con sensibilidad seleccionable de 32,64 y 128
* Regulador de alimentación para celdas de carga y fuentes de alimentación analógicas ADC.
* Oscilador que no requiere ningún componente externo.
* Característica Power-on-rest.
* Control digital sencillo e interfaz en serie.
* Tiene un pin que establece la cantidad de valores que entrega por segundo. Este pin puede estar en HIGH o LOW y entrega 10 SPS u 80 SPS (con aumento del ruido)
* Rechazo simultáneo de la alimentación de 50 y 60 Hz
* Tensión de alimentación: 2,6V~5,5V
* Temperatura de trabajo: -40~85°C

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
- Es recomendable llevar a cabo la calibración con un valor cercano al valor máximo de la celda.
- Para señales débiles, antes del ADC es necesario montar un amplificador porque los niveles de tensión son muy bajos a la salida de la celda de carga. Se puede usar por ejemplo un ina125p o un operacional de baja figura de ruido como un op71.
- El HT711 es mejor emplearlo a 5V, porque es menos susceptible a ruido
- El chip HX711 ADC incluye una amplificación de 128x de la señal, pero como esto también amplifica el ruido, y sabemos que la mayoría de los ADCs de 22-24 bits tienen un límite de ruido de alrededor de 20-21 bits, dudo que la amplificación esté ayudando con la resolución

### Otros transmisores de celda:
- El CS5532 es un ADC con amplificador integrado
- El modelo AD7714 es de 24 bits y tiene además varios canales
- Una opción mejor al HT711 es el ADS1232 (http://www.ti.com/product/ADS1232), más documentado pero más complejo de montar

***
Capítulos relacionados:
- [Factores que afectan a la precisión](https://github.com/maker-sixlegs/qcInsecta-wiki/wiki/Factores-que-afectan-a-la-precisi%C3%B3n)