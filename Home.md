# Wiki for qcInsecta Project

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
