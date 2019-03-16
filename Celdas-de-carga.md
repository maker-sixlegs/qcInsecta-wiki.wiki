## Consideraciones iniciales
- Capacidad de carga: 200 gr es suficiente
- Resolución: 0,001 gr si es posible

## Definiciones
**Una celda de carga es un transductor** capaz de convertir una fuerza aplicada, en una señal eléctrica. Este proceso se lleva a cabo a través de las galgas de la celda de carga, configuradas en un puente Wheatstone.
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


Creep and MDLOR in that document says creep typically would decrease proportional to load. So if the creep is 50gm at 90% load (45kg), it might be 5gm at 9% load (4.5kg)
