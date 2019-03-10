- Capacidad de carga: 200 gr es suficiente
- Resolución: 0,001 gr si es posible

- Es necesario un transmisor de celda de carga HX711

**Una celda de carga es un transductor** capaz de convertir una fuerza aplicada, en una señal eléctrica. Este proceso se lleva a cabo a través de las galgas de la celda de carga, configuradas en un puente Wheatstone.
> El Puente de Wheatstone está conformado por cuatro resistencias, y configurado para determinar el valor de una resistencia desconocida, con las resistencias conectadas en dos conjuntos de dos resistencias. Se toman dos nodos para polarizar el puente, y los otros dos nodos para medir la diferencia de tensión

Transmisor de celda de carga HX711
- Es un módulo que actúa de interfaz entre la celda de carga y el microcontrolador
- Transforma la lectura analógica a digital a través de su conversor A/D interno de 24 bits

La configuración sería:
| Celda 1 | Celda 2 |
| ------- | ------- |
| Celda 3 | Celda 4 |






***
**Fuentes**
- https://naylampmechatronics.com/blog/25_tutorial-trasmisor-de-celda-de-carga-hx711-ba.html