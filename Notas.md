- Las reseñas de otros usuarios no se pueden ver, y los perfiles tampoco
- quitar la pestaña de usuarios en el buscador de películas, series...
- Hay que meter una foto de perfil por defecto si no se ha metido ninguna. 
- Cambiar H1.8, en videojuegos no vamos a registrar el porcentaje completado.
- Puedo consultar mis géneros favoritos??? (H1.10)
- Meter en H2.2 y 2.3: se pueden buscar usuarios también (o crear historia de usuario nueva).
- La 2.4 está hecha??? Se muestran recomendaciones en la ficha técnica de las obras???
- La 2.6 está hecha??? Puedo ver las listas públicas de otros usuarios? Las listas tienen una descripción?
- La 3.3 está hecha??? Puedo navegar entre creadores relacionados??? 
- Hay que hacer que si no se puede mandar el correo de verificación, tu correo no se guarde en la base de datos (si da tiempo) 
- La 7.5 está hecha?? Puedo mandar un enlace a una lista pública para compartirla???
- Primeras obras aparecidas (idioma), hacer un filtro por idioma de las obras de las apis.
- Al crear una obra indicar el idioma.
- Al buscar te salen las obras con el título más parecido o las más populares con ese título.
- Añadir modo oscuro (si da tiempo)
- Mejorar el visual de la web, en cuanto a espacios. Actividad reciente ponerlo en formato pestaña.
- Se puede añadir una foto al subir una obra.






INFORME:
- Ver si cambiaríamos el tamaño y el tiempo estimado de las historias de usuario después de haberlas hecho (si)
- Cuántas líneas de código tiene cada HU
- Reflexión sobre cómo hicimos las estimaciones y, con lo que sabemos del proyecto, cómo las haríamos ahora (qué cambiaríamos o qué cambiaríamos de cómo las hemos hecho). Importante: no nos dio tiempo a hacer todo. De haberlo sabido antes, hubiésemos sido menos ambiciosos, o hubiésemos estimado los sprint de otra forma. 


Sprint 4:
- cambiar la foto de perfil y el banner a uno por defecto
- poner los generos
- comprobar los favoritos de libros del perfil (no funciona intercambiarlos de orden y empiez en el 2)
- cambiar ala interfaz del perfil
- poner foto en obras
- para el momento en el que hagamos seguir a usuarios hay que poner nombre de usuario


- Hay que marcar en el kanban las historias de este sprint en "en progreso"/"ready".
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

Sprint 3:
1. buscar usuarios/listas ajenas con el buscador 2.6
2. darle al intro para buscar.
3. mejorar el frontend.
4. mirar como hacer que la pagina vaya mas rapido.
5. poner estrellas en las valoraciones.
6. subir obras como autor 1.3
7. marcar el progreso de una obra 1.8
8. meter obras automaticamente, para poner mas detalles en la ficha tecnica.
9. que salgan los generos de las obras en la fichas tecnica.
10. que salgan todas las obras automaticamente antes de buscar nada.
11. incluir enlace al creador en la ficha tecnica 3.1/3.2/3.3
12. incluir foto de perfil/banner en la biografia 4.2/4.4
13. poner un circulito en la esquina superior derecha para acceder rapidamente al perfil.
13. crear un logo de la pagina y ponerlo en el inicio.


