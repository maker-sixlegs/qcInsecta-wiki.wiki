## Consideraciones iniciales
- Capacidad de carga: 200 gr es suficiente
- Resolución: 0,001 gr si es posible

## Definiciones
**Una celda de carga es un transductor** capaz de convertir una fuerza aplicada, en una señal eléctrica. Las celdas de carga de galgas extensométricas convierten la carga que actúa sobre ellas en señales eléctricas. La medición se realiza con patrones de resistencias muy pequeños llamados galgas extensométricas (placas de circuito pequeñas y flexibles). Las galgas se adhieren a una viga o elemento estructural que se deforma cuando se aplica el peso, deformando a su vez la galga extensométrica. A medida que el extensómetro se deforma, su resistencia eléctrica cambia en proporción a la carga.

![Celda de carga montada](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/load_cell.jpg)

Este proceso se lleva a cabo a través de las galgas de la celda de carga, configuradas en un puente Wheatstone.
> El Puente de Wheatstone está conformado por cuatro resistencias, y configurado para determinar el valor de una resistencia desconocida, con las resistencias conectadas en dos conjuntos de dos resistencias. Se toman dos nodos para polarizar el puente, y los otros dos nodos para medir la diferencia de tensión.

Esquema del puente (Fuente: Wikipedia):
![Puente de Wheatstone](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/1024px-Wheatstonebridge.svg.png)

Una galga extensiométrica es un dispositivo eléctrico hecho de un material cuya resistencia cambia con tensión, generalmente se manifiesta como deformación. Estos se utilizan en las celdas de carga diseñadas para desviar en respuesta a una carga. La mayoría de las celdas de carga están diseñadas con una configuración de viga que se dobla bajo carga, aunque algunos utilizan la extensión en la sección transversal resultante de compresión longitudinal o axial. Generalmente estos dan un resultado menos lineal que las configuraciones de flexión, haciendo presente la calibración. 

### Sensibilidad
La sensibilidad viene expresada en mV/V. Por ello, en una celda de carga de 100 kg con una sensibilidad de 2mV/V, indica que si le aplicamos a la celda 10V de alimentación, y no le colocamos ningún peso, la celda envía una señal de 0.00 mV. Si le coloca un peso de 100 Kg, obtendremos 20mV de señal.

### Consideraciones
* Las celdas son instrumentos de precisión y deben manejarse con cuidado
* Atender a los rangos de temperatura de funcionamiento de las celdas
* En el caso de instalar una celda monoplato es preciso verificar que la dimensión del plato no exceden la capacidad de tolerancia de la celda; que el cruce de las diagonales del plato coincidan con el cruce de las diagonales de la vista en planta de la celda; y que el lado más largo del plato sea paralelo al lado más largo de la celda
* Montar las celdas de carga en una estructura de soporte y una placa de base rígida asegura una transferencia de carga homogénea de la base de la celda de carga a la estructura de soporte. Esta estructura también debe tener la capacidad de soportar las fuerzas correspondientes a la carga. El montaje de soportes puede ser necesario para la adecuación a la instalación de celdas de carga
* Proteger las celdas de sobretensiones 

### Definiciones y conceptos técnicos
* [Transducer Techniques: Load Cell Terminology](https://www.transducertechniques.com/load-cell-terminology.aspx)
* [Interface: Technical Library](https://www.interfaceforce.com/support/technical-library/)
* [https://www.phidgets.com/docs/Load_Cell_Primer#Load_Cell_Specification_Glossary](Phidgets: Load Cell Specification Glossary)
* [Control Weight: Load Cell Wire Colors](http://www.controlweigh.com/loadcell_colors.htm)
