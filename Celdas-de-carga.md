## Consideraciones iniciales
- Capacidad de carga: 200 gr es suficiente
- Resolución: 0,001 gr si es posible

## Definiciones
**Una celda de carga es un transductor** capaz de convertir una fuerza aplicada, en una señal eléctrica. La flexión durante el proceso de pesaje se mide con galgas extensométricas unidas en puntos de la celda. Siempre y cuando la carga se aplique en el lugar adecuado de la célula de carga, los galgas extensométricas proporcionan un señal eléctrica proporcional. Este proceso se lleva a cabo a través de las galgas de la celda de carga, configuradas en un puente Wheatstone.
> El Puente de Wheatstone está conformado por cuatro resistencias, y configurado para determinar el valor de una resistencia desconocida, con las resistencias conectadas en dos conjuntos de dos resistencias. Se toman dos nodos para polarizar el puente, y los otros dos nodos para medir la diferencia de tensión.

Esquema del puente (Fuente: Wikipedia):
![Puente de Wheatstone](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/1024px-Wheatstonebridge.svg.png)

### Sensibilidad
La sensibilidad viene expresada en mV/V. Por ello, en una celda de carga de 100 kg con una sensibilidad de 2mV/V, indica que si le aplicamos a la celda 10V de alimentación, y no le colocamos ningún peso, la celda envía una señal de 0.00 mV. Si le coloca un peso de 100 Kg, obtendremos 20mV de señal.

### Consideraciones
* Las celdas son instrumentos de precisión y deben manejarse con cuidado
* Atender a los rangos de temperatura de funcionamiento de las celdas
* En el caso de instalar una celda monoplato es preciso verificar que la dimensión del plato no exceden la capacidad de tolerancia de la celda; que el cruce de las diagonales del plato coincidan con el cruce de las diagonales de la vista en planta de la celda; y que el lado más largo del plato sea paralelo al lado más largo de la celda
* Proteger las celdas de sobretensiones 

### Interpretación de los parámetros principales
* 










Creep and MDLOR in that document says creep typically would decrease proportional to load. So if the creep is 50gm at 90% load (45kg), it might be 5gm at 9% load (4.5kg)

V0 es la salida ideal sin carga (si MDLOR era cero) y VL es la salida ideal con carga L (si la fluencia era cero). Entonces si la fluencia es de 0.1% en 30 minutos y el MDLOR es de 0.2% en 10 minutos, cuando le pongo una carga L, la salida alcanzará VL y puede aumentar 0.1% en 30 minutos y se estabiliza, cuando despegue esta carga L, la salida alcanzará V0 pero puede disminuir 0.2% en 10 minutos y luego se estabiliza

Puede utilizar esta fórmula para estimar la resolución libre de ruido: (carga total de la escala) / ((2^bits)*0.128*S) donde bits = bits libres de ruido y S=sensibilidad de la celda de carga en mV/V, siempre que la ganancia sea 128 (la habitual para el canal A del HX711), S sea inferior a 3.9 (por lo que 0.128*S<0.5), y que ninguna carga en la escala produzca un voltaje diferencial (a través de A+ y A-) de aproximadamente cero (es decir, que esté utilizando la mitad del rango completo del ADC).

Si esas condiciones son verdaderas, entonces en su caso con carga a escala completa = 200.000 gr, bits = 16, y S=3,9 mV/V, entonces la resolución libre de ruido sería de 6 gr, o 1/32.000 de escala completa.  Para otro ejemplo, si de hecho bits=14 y si S=1mV/V, entonces NFR=95 gr, o 1/2.000 de escala completa.





