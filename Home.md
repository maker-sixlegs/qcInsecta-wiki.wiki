# Wiki for qcInsecta Project

qcInsecta pretende ser un sistema de control de calidad para insectos. Debe entenderse control de calidad (QC) como el proceso de verificación de ciertos parámetros indicadores del estado morfológico de los individuos a estudiar. Con esto podemos incluir los parámetros indicadores en procesos de _QC comerciales_, _investigación_, _caracterización morfogenética_, etc.

En los **procesos de calidad comerciales** los parámetros más interesantes a contemplar suelen ser la capacidad de búsqueda, su capacidad de alimentarse, tiempo de vida, capacidad de vuelo, ratios de supervivencia en condiciones controladas, fecundidad, fertilidad, tamaño, peso, etc. Por ejemplo, en el QC de enemigos naturales que se compran para el control de plagas, la capacidad de búsqueda, la fecundidad, la fertilidad o su ciclo de vida son esenciales para establecer la calidad del producto final. Sin embargo, este tipo de control no suele realizarse, por ser caro y laborioso. Normalmente el QC en estos casos se limita a un simple conteo, % de mortalidad y algunas observaciones subjetivas (estado de conservación o humedad aparente del sustrato).

**En investigación**, los parámetros de control son simplemente esenciales para establecer indicadores a lo largo de la experimentación. Si por ejemplo se desea obtener la tabla de vida de un insecto, algunos parámetros a contemplar son: ciclo de vida, fecundidad, fertilidad o ratio sexual; además, para cada estadio del insecto, longevidad, tamaño, peso y descripción morfológica. En este tipo de estudios suele compararse la variación de estas variables a diversas temperaturas, y en ocasiones, con diferentes tipos de sustratos de alimentación. Algo similar ocurre al llevar a cabo **caracterizaciones morfogenéticas**. La toma de datos en estos escenarios suele limitarse a un número reducido de individuos, fácilmente manejables y caracterizables, estableciendo modelos experimentales con varios tratamientos y repeticiones. 

En un **escenario industrial**, en el que se manejan millones de insectos diariamente, el cumplimiento de los parámetros de calidad es igualmente esencial. Sistemas industriales de producción de insectos (y ácaros), son aquellos en los que se producen millones de individuos en condiciones controladas. Algunos ejemplos son:
* Producción de depredadores y parásitos para el control biológico de plagas
* SIT (Sterile Insect Technique), un método biológico para el manejo de plagas de insectos clave de importancia agrícola y médica/veterinaria
* 


, como en biofábricas para producir depredadores y parásitos para control biológico, factorías para producir polinizadores, biofábricas para la producción de insectos estériles para el control de plagas. En los últimos años, 



El planteamiento es el siguiente:
1. Construir un sistema básico con reconocimiento visual y una balanza
     - Localizar precios y plazos de entrega de balanza y conectores para el sistema de pesado
          - Arduino+ESP (o NodeMCU), Rpi, cámara, balanza, convertidor, etc.
     - Investigar sobre reconocimiento visual y machine learning
          - Contemplar IR como opción menos elegante
          - Investigación previa de antecedentes
          - Pruebas con fotografías de larvas solicitadas por ejemplo a Entosur
     - Prueba básica de funcionamiento con armazón de madera y monitor serie, junto a larvas de 
     verdad

2. Añadir pantallas y conexión a base de datos
     - Pantalla 1: muestra información sobre la conexión a la red y a la base de datos
     - Pantalla 2: muestra información sobre los datos introducidos en la tabla
     - Pantalla 3: LED display con información sobre el peso en tiempo real
     - Alternativa: pantalla touchscreen con un programa de control
     - Alternativa: emplear una balanza comercial y puentear las pantallas LED y las botoneras
     - Añadir botón para el envío de los datos
     - Posible botón para conectar o desconectar el funcionamiento de la red
     - Añadir reconocimiento de larvas de varios tamaños, PP, pupas y adultos

3. Dispositivo de mayor envergadura
     - Cinta transportadora con control de altura, sistema para evitar derrames, sistema de rechazo
     - Sistema circular de vasos para recibir las larvas y hacer el pesado automático
