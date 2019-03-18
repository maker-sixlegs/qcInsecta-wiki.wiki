El planteamiento es el siguiente:
1. Investigar sobre celdas de carga, transmisores, y especialmente los parámetros que determinan la precisión del sistema de pesaje.
2. Probar un sistema básico inicial de pesaje, con una programación básica de tara y corrección de errores.
3. Hackear una balanza comercial, y validar el código desarrollado.
**4. Crear un modelo de balanza básico definitivo**
     - Emplear si es posible una balanza de laboratorio averiada
     - Extraer toda la electrónica para dejar en la balanza sólo la celda y el transmisor, y el resto de cableado en la unidad de control (Rpi+Arduino)
     - Conectar el sistema a una base de datos, para el envío de las pesadas
5. Investigar sobre piezo ultrasónico como sistema "Knock" de conteo
6. Investigar y montar una cinta transportadora que permita la separación espacial de las larvas
7. Testear un sistema de cinta + knock
8. Crear un modelo de cinta + knock + balanza
     - Crear software de control
9. Investigar sobre sistemas de reconocimiento visual
     - Testear el sistema con larvas de varios tamaños
     - Intentar determinar el tamaño de las larvas
     - Combinar cinta + reconocimiento visual
10. Construir un sistema de cinta + reconocimiento (=conteo) + balanza
     - Adaptar software de control
       - Añadir pantallas y conexión a base de datos
       - Pantalla 1: muestra información sobre la conexión a la red y a la base de datos
       - Pantalla 2: muestra información sobre los datos introducidos en la tabla
       - Pantalla 3: LED display con información sobre el peso en tiempo real
       - Alternativa: pantalla touchscreen con un programa de control
       - Alternativa: emplear una balanza comercial y puentear las pantallas LED y las botoneras
       - Añadir botón para el envío de los datos
       - Posible botón para conectar o desconectar el funcionamiento de la red
       - Añadir reconocimiento de larvas de varios tamaños, PP, pupas y adultos
11. Dispositivo de mayor envergadura
     - Cinta transportadora con control de altura, sistema para evitar derrames, sistema de rechazo
     - Sistema circular de vasos para recibir las larvas y hacer el pesado automático