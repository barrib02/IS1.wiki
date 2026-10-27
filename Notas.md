- Hay que meter las historias de usuario 1.12, 11.1, 2.8 y 2.9 en el kanban.
- Hay que marcar en el kanban las historias de este sprint en "en progreso"/"ready".
- Hay que ponerle tamaño a las historias de usuario.
- Hay que hacer la gestión de riesgos.
- Hay que hacer pruebas unitarias al menos, pero también de caja blanca/negra (es un requisito de cara al proyecto).
- Hay que buscar la API de obras para no meterlas manualmente todas. 
https://developers.google.com/books/docs/v1/using?hl=es-419 
(he encontrado esto)


CLASE TEORÍA 27/10
- Hay que hacer pruebas unitarias de todo el proyecto.
No se prueban las partes interactivas del código. Son pruebas que prueban trozos pequeños e independientes de código, son pruebas simples para verificar que el código hace lo que tiene que hacer. Hay que ir acumulando las pruebas y poder ir ejecutándolas todas todo el rato. Escribo código de las pruebas, escribo el código, compilo y ejecuto. Se usa para ver que al añadir código no "rompemos" lo que ya funcionaba antes. 
¿Hace lo que quiero? ¿Hace lo que quiero siempre? ¿Puedo confiar en ese código? ¿Sirven las pruebas para mostrar cómo usar el código? Comprobar los casos extremos, y ver que más allá no funcionan y lanza errores si lo tiene que hacer. Va a haber mucho código de pruebas. 

Cómo probar: 
- Decidir cómo probar cada método
- Escribir el código de las pruebas
- Escribir el código
- Ejecutar la prueba
- Ejecutar todas las pruebas

Automatización de pruebas:
Hay frameworks que sirven para automatizar el proceso de prueba, como por ejemplo, JUnit. JMeter es para aplicaciones web y se pueden medir más cosas (por ejemplo la carga). En el campus hay enlaces para pruebas automáticas (son librerías para hacer pruebas automáticas). En la presentación hay un ejemplo de cómo se usa el JUnit. 

Cómo organizar los tests: 
- No entremezclar el código de los tests con el código que se prueba
- No mezclar las clases de test con las clases que se entregan 
- Crear: 
1. un directorio al mismo nivel que el src (creo que ya está) 
2. La misma estructura de paquetes (creo que ya está) 
3. Las clases test en el mismo paquete que la clases probadas. 

Propiedades de las pruebas;  automáticas, completas, repetibles, independientes, profesionales. 

**TheThreeRulesOfTdd: suele poner preguntas en el examen sobre el contenido de esta página **. Explica cómo funcionan las pruebas creo. 




