Los sensores analógicos funcionan midiendo un parámetro del mundo real como la temperatura, la presión o el peso y convirtiéndolo en una tensión analógica que puede ser medida por un ordenador. Una vez que el ordenador tenga esta tensión, podemos realizar un cálculo en nuestro programa para volver a convertirla en unidades con las que pueda trabajar (por ejemplo, °C, kPa o kg). Muchos sensores incluirán una fórmula en su documentación que describe esta relación entre su salida de voltaje y la cantidad medida. Esta es una solución razonable cuando la variación de parte a parte en una línea de productos es muy baja, pero a menudo es lo suficientemente alta como para que una fórmula que es exactamente correcta para un sensor pueda ser inexacta para otro sensor del mismo modelo. Para resolver este problema, generalmente recomendamos que genere su propia fórmula para cada sensor individual que utilice en su proyecto. Este proceso, llamado calibración, es un paso muy importante para lograr la máxima precisión.

## El proceso de calibración

En el sentido general, la relación entre la tensión de salida del sensor y el parámetro medido puede ser descrita por alguna función f(x). Para determinar qué función f(x) es la adecuada para un sensor dado, primero tenemos que obtener algunos datos. Como ejemplo, he empleado los datos de usaremos del ejemplo de la [documentación de Phidgets](https://www.phidgets.com/docs/Calibrating_Analog_Sensors), que emplea una celda de carga de 5 Kg.

Para comenzar la calibración, llevamos a cabo una serie de pesadas con objetos de pesos conocidos. Lo más apropiado es emplear masas calibradas, como las masas certificadas M1 y M2, que se emplean para calibrar balanzas comerciales. El número de pesadas a realizar será el suficiente para obtener una nube de datos que podamos observar que se conforman alrededor de una posible recta de regresión.

![Representación gráfica de los datos](https://github.com/maker-sixlegs/qcInsecta-wiki/blob/master/resources/images/Linear_regression.png)

* La fórmula generada es f(x): 5.125E6x - 1.1595

Donde x es nuestro V/V medido desde la celda de carga y f(x) es el peso calculado. La fórmula con la que terminemos convertirá nuestro voltaje medido en la misma unidad que usamos para tomar los puntos de datos inicialmente, ya sean libras, gramos o toneladas.