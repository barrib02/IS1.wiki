> **Cómo leer esta página.** Cada entrada indica el sprint al que pertenece cuando está confirmado. Los días **10, 11 y 12/11/2026: sin actividad** (no se trabajó esos días, por eso no hay daily). Las entradas anteriores al 07/11 no llevan sprint porque las fechas exactas de los Sprints 1 y 2 no se registraron: [pendiente: añadir el sprint].

# 13/12/2026 (Sprint 5)

## ¿Qué hemos hecho?

- Hemos revisado entre dos personas la parte de Iyán (H9.2 Niveles, H9.3 Logros y gestión de moderadores) tras subirla, porque no funcionaba.
- Hemos corregido la carga del nivel y de los logros: el script de la página tenía un nombre distinto del que se pedía en el HTML, los estilos estaban mal colocados en el CSS y faltaba la página de gestión de moderadores.
- Hemos corregido un error al abrir el perfil: dos peticiones simultáneas intentaban guardar los mismos puntos y la base de datos rechazaba el duplicado. Ahora la inserción la resuelve la propia base de datos.
- Hemos detectado que la base de datos compartida mantenía una restricción antigua sobre los nombres de los logros y la hemos eliminado a mano.
- Hemos separado lo que miden las insignias y los logros: las insignias premian los primeros pasos y los logros miden variedad, constancia, aportación y reconocimiento de otros usuarios.
- Hemos creado la historia H8.4 (Gestionar moderadores) a partir de la parte pendiente de H8.1.
- Hemos añadido pruebas de puntos, niveles, logros y gestión de moderadores (ahora hay 876 pruebas con un 80 % de cobertura).

## ¿Qué vamos a hacer?

- Preparar la revisión del sprint y la demo.
- Terminar la documentación de las historias del sprint.

# 08/12/2026 (Sprint 5)

## ¿Qué hemos hecho?

- Hemos avanzado en la historia de usuario H5.1 (Configuración de notificaciones), creando la entidad, el repositorio, el servicio y el controlador de las preferencias de notificación de cada usuario.
- Hemos añadido a la página de configuración una sección de notificaciones con categorías (comentarios, me gusta, seguidores, solicitudes de amistad, insignias y moderación) que se activan y desactivan con un guardado automático y que se mantienen entre sesiones.
- Hemos hecho que todas las notificaciones respeten la configuración del usuario: si una categoría está desactivada, la notificación no se genera.
- Hemos avanzado en la historia de usuario H5.2 (Notificaciones de interacción), añadiendo las notificaciones de nuevo seguidor y de solicitud de amistad aceptada, que avisa a quien envió la solicitud.
- Hemos guardado en cada notificación la reseña a la que se refiere, para que al pulsar una notificación de comentario o me gusta se lleve directamente a esa reseña, resaltándola. Las notificaciones de seguimiento y solicitud llevan al perfil del usuario y las de insignia, a las insignias del perfil.
- Hemos creado los avisos del navegador: se pide el permiso al usuario, se guarda su respuesta y se comprueban las notificaciones nuevas de forma periódica para mostrar un aviso del sistema, que marca la notificación como leída al pulsarla.
- Hemos avanzado en la historia de usuario H9.1 (Insignias), definiendo 14 insignias con sus requisitos y guardando las que consigue cada usuario, sin que se puedan duplicar.
- Hemos hecho que las insignias se concedan automáticamente tras cada acción relevante del usuario y que se le notifique al desbloquear una nueva.
- Hemos mostrado las insignias en el perfil, distinguiendo las conseguidas de las bloqueadas, y también en el perfil de otros usuarios, respetando su configuración de privacidad.
- Hemos añadido la exportación de las insignias junto al resto de datos exportables.
- Hemos preparado las pruebas unitarias de las insignias, de las preferencias de notificación, de la generación de notificaciones y del filtro de concesión de insignias.

## ¿Qué vamos a hacer?

- Ejecutar las pruebas unitarias y corregir los posibles fallos.
- Integrar los cambios con el resto de desarrollos del sprint y resolver posibles conflictos, sobre todo en el perfil (pestañas de insignias) y en la página de notificaciones.
- Realizar la revisión cruzada de funcionalidades con otro miembro del equipo.
- Realizar la revisión conjunta de la aplicación completa y preparar la demo.

# 06/12/2026 (Sprint 5)

## ¿Qué hemos hecho?

1. Hemos mejorado el buscador, incorporando filtros de idioma y una ordenación de las obras según su relevancia y popularidad, tanto externa como interna.
2. Hemos incorporado el almacenamiento de idiomas y géneros de las obras externas, permitiendo también registrar nuevos géneros dinámicamente.
3. Hemos desarrollado un sistema de recomendaciones personalizadas basado en las valoraciones, los favoritos y las preferencias de cada usuario.
4. Hemos incorporado la selección del país en la configuración del usuario para consultar la disponibilidad de películas y series en las plataformas correspondientes.
5. Hemos optimizado el rendimiento del buscador mediante una caché temporal, la ejecución simultánea de consultas a las APIs externas y mejoras en el autocompletado.
6. Hemos conseguido reducir un 97,5 % el tiempo medio de las búsquedas repetidas mediante el uso de la caché.
7. Hemos mejorado la presentación visual de las fichas de las obras y del perfil.
8. Hemos desarrollado 230 nuevas pruebas unitarias, recuperado 6 pruebas anteriores y corregido los errores detectados durante su ejecución.

## ¿Qué vamos a hacer?

1. Actualizar las historias de usuario, sus criterios de aceptación y el tablero Kanban.
2. Documentar las funcionalidades desarrolladas, las pruebas unitarias y los resultados de la optimización.


# 05/12/2026 (Sprint 5)

## ¿Qué hemos hecho?

- Hemos avanzado en la historia de usuario H1.3 (Subir obra), permitiendo añadir una foto de portada al subir o editar una obra.
- Hemos creado el endpoint de subida de la imagen, con validación de formato (JPG, PNG y WEBP) y de tamaño máximo (5 MB), y comprobación de que solo el autor o un moderador pueden cambiarla.
- Hemos añadido el campo de archivo con vista previa al formulario de subida y edición de obras.
- Hemos mostrado la portada de la obra en su ficha, en las listas y en el panel de moderación, para que los moderadores puedan revisarla antes de validar.
- Hemos hecho que, si el autor cambia la foto de una obra, esta vuelva a revisión, igual que al editar el resto de sus datos.
- Hemos comenzado la historia de usuario H8.2 (Reportar contenido), creando la entidad, el repositorio, el servicio y el controlador de los reportes.
- Hemos registrado en cada reporte su motivo, su estado (pendiente, resuelto o descartado) y el moderador que lo revisa.
- Hemos añadido el botón para reportar reseñas y comentarios, con un formulario para elegir el motivo.
- Hemos evitado que un usuario pueda reportar su propio contenido o reportar dos veces lo mismo.
- Hemos creado la pantalla de revisión de reportes para los moderadores, desde la que pueden eliminar el contenido reportado o descartar el reporte.
- Hemos preparado la mejora visual: hemos analizado la hoja de estilos común y definido las variables de color necesarias para el modo oscuro.

## ¿Qué vamos a hacer?

- Terminar el modo oscuro: aplicar las variables de color en la hoja de estilos y en las páginas, añadir el botón para cambiar de modo y guardar la preferencia del usuario.
- Mejorar los espacios de toda la web y revisar la consistencia de la interfaz, reutilizando en la hoja de estilos común las clases que están repetidas en varias páginas.
- Realizar las pruebas unitarias de la subida de fotos y de los reportes.
- Revisar la consistencia visual de las reseñas, comentarios y valoraciones con el resto de la aplicación, incluyendo el nuevo botón de reportar.
- Preparar la documentación técnica y de usuario de las funcionalidades implementadas.
- Integrar los cambios con el resto de desarrollos del sprint y resolver posibles conflictos, sobre todo en la hoja de estilos y en la barra de navegación.
- Eliminar los datos de ejemplo de la base de datos antes de la entrega.

# 04/12/2026 (Sprint 5)

## ¿Qué hemos hecho?
1. Hemos completado la historia de usuario H4.2 (Foto de perfil), estableciendo una imagen de perfil por defecto para aquellos usuarios que no hayan subido una fotografía propia.
2. Hemos completado la mejora de la historia H6.1 (Registro), garantizando que el correo electrónico no se almacene en la base de datos cuando falle el envío del correo de verificación.
3. Hemos desarrollado la historia de usuario H2.7 (Tendencias), incorporando una sección dedicada a mostrar el contenido más popular de la plataforma. Se considera el contenido con más valoraciones al más popular.
4. Hemos organizado las tendencias por tipo de obra para facilitar la navegación y el descubrimiento de contenido.
5. Hemos habilitado el acceso directo a la ficha técnica de cada obra desde la sección de tendencias.
6. Hemos implementado la actualización automática de las tendencias con una periodicidad de menos de 24 horas.
7. Hemos desarrollado la historia de usuario H8.3 (Suspender usuarios), permitiendo a los administradores suspender cuentas que incumplen las normas de la comunidad.
8. Hemos añadido la funcionalidad para restaurar cuentas previamente suspendidas.
9. Hemos incorporado un historial de sanciones para registrar las acciones administrativas realizadas sobre los usuarios.
10. Hemos garantizado que las cuentas suspendidas no puedan iniciar sesión mientras la sanción permanezca activa.
11. Hemos realizado pruebas funcionales y de integración para validar el correcto comportamiento de las nuevas funcionalidades implementadas.

## ¿Qué vamos a hacer?
1. Corregir las incidencias detectadas durante las pruebas unitarias.
2. Revisar la consistencia visual de la sección de reseñas, comentarios y valoraciones con el resto de la aplicación.
3. Preparar la documentación técnica y de usuario correspondiente a las nuevas funcionalidades implementadas.
4. Integrar los cambios con el resto de desarrollos del sprint y resolver posibles conflictos o incompatibilidades.

# 30/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos completado la historia de usuario 2.4 (Obras similares): las fichas de las obras muestran recomendaciones en un desplegable, calculadas por géneros compartidos.
2. Hemos indicado en cada recomendación los géneros en común con la obra original y hemos enlazado cada una con su ficha.
3. Hemos garantizado un mínimo de cinco recomendaciones, tanto en las obras del catálogo de Shelfie como en las externas (TMDB, Google Books y RAWG).
4. Hemos completado la historia de usuario 3.3 (Creadores relacionados): las fichas muestran el director, autor o desarrollador de la obra con enlace a su página.
5. Hemos creado la página de creador, que muestra sus obras y un desplegable de creadores relacionados por géneros, con los géneros en común y los proyectos compartidos.
6. Hemos añadido un buscador de creadores en la sección de búsqueda, que consulta el catálogo de Shelfie, TMDB, Google Books y RAWG.
7. Hemos hecho públicos los endpoints de recomendaciones y creadores para que puedan consultarse sin iniciar sesión.
8. Hemos mostrado los géneros en la ficha técnica de los libros de Google Books.
9. Hemos añadido un selector de géneros (hasta cinco) al formulario de subida y edición de obras, de modo que las obras de la comunidad también aparecen en las recomendaciones.
10. Hemos comprobado el funcionamiento de las recomendaciones, los creadores relacionados y el buscador directamente con la API.

## ¿Qué vamos a hacer?
1. Eliminar los datos de ejemplo de la base de datos antes de la entrega.
2. Realizar la revisión conjunta de la aplicación cuando finalice el desarrollo del sprint.
3. Corregir los errores que surjan en las pruebas de integración con el resto de funcionalidades del Sprint 4.
4. Revisar la consistencia visual de los nuevos desplegables con el resto de la interfaz.

# 28/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos acabado la historia 7.3. 
2. Hemos implementado la persistencia de comentarios en base de datos, creando las entidades, repositorios, servicios y controladores necesarios.
3. Hemos conectado los comentarios con las reseñas para que cada reseña muestre sus comentarios asociados correctamente.
4. Hemos desarrollado la interfaz de usuario para visualizar comentarios, incluyendo la carga dinámica y la opción de desplegar información adicional desde la ficha de una obra.
5. Hemos integrado las reseñas de la comunidad en la vista de detalle de las obras, mostrando inicialmente las más relevantes y permitiendo cargar más contenido bajo demanda.
6. Hemos completado la historia de usuario 7.4 (Me gusta en reseñas), permitiendo que los usuarios puedan indicar que una reseña les ha resultado útil.
7. Hemos implementado la funcionalidad para añadir y retirar "me gusta" sobre las reseñas, actualizando el contador en tiempo real.
8. Hemos adaptado los endpoints y servicios necesarios para gestionar las interacciones de los usuarios con las reseñas.
9. Hemos desarrollado y revisado las pruebas unitarias asociadas a las funcionalidades de comentarios y valoraciones positivas.
10. Hemos realizado pruebas de integración para validar la correcta interacción entre reseñas, comentarios y sistema de "me gusta".
11. Hemos hecho la historia 7.1

## ¿Qué vamos a hacer?
1. Revisar el seguimiento de los usuarios. 
2. Eliminar los datos de ejemplo de la base de datos antes de la entrega.

# 25/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos finalizado la integración de las APIs de TMDB, Google Books y RAWG.
2. Hemos mejorado la búsqueda de obras y comprobado las posibles coincidencias antes de registrar nuevas obras.
3. Hemos adaptado los estados de las obras según su tipo y su visualización en perfiles y listas.
4. Hemos completado la historia de usuario 4.5 (Historial de actividad).
5. Hemos implementado la historia de usuario 5.3 (Privacidad del perfil), dejando preparada la integración con el sistema de amigos.
6. Hemos completado la historia de usuario 6.3 (Recuperación de contraseña).
7. Hemos incorporado la validación de temporadas y episodios reales de las series.
8. Hemos desarrollado y superado las pruebas unitarias y funcionales correspondientes.
9. Hemos realizado una copia de seguridad de la base de datos principal y eliminado las obras manuales utilizadas durante las pruebas.
10. Hemos actualizado y verificado el funcionamiento de la aplicación con la base de datos principal.

## ¿Qué vamos a hacer?
1. Continuar con el desarrollo de las tareas restantes del Sprint 4 por parte del resto del equipo.
2. Integrar las funcionalidades sociales con las opciones de privacidad del perfil.
3. Implementar la parte social de la aplicación para poder integrar el perfil público o exclusivo de amigos.
3. Realizar la revisión conjunta de la aplicación cuando finalice el desarrollo del sprint.

# 23/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos avanzado en la integración de las APIs de TMDB y Google Books para incorporar películas, series y libros a la aplicación.
2. Hemos mejorado las fichas de las obras, incluyendo sus imágenes, información y plataformas disponibles.
3. Hemos adaptado el almacenamiento de las obras externas para optimizar el espacio utilizado en la base de datos.
4. Hemos creado una rama de pruebas en Neon para trabajar sin afectar a la base de datos principal.
5. Hemos realizado pruebas de integración de las APIs con las funcionalidades existentes.

## ¿Qué vamos a hacer?
1. Finalizar la integración de las APIs, incluyendo RAWG para los videojuegos.
2. Mejorar la búsqueda de obras y los estantes de recomendaciones.
3. Revisar y limpiar las obras introducidas manualmente durante las pruebas.
4. Continuar con el desarrollo de las historias de usuario asignadas al Sprint 4.


# 22/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos corregido la navegación desde los favoritos hacia las fichas de TMDB.
2. Hemos adaptado la información devuelta por el sistema de favoritos para identificar las obras externas.
3. Hemos comprobado que las películas de TMDB se abren correctamente desde las listas y los favoritos.
4. Hemos revisado y corregido un error introducido en el código del perfil.
5. Hemos verificado el funcionamiento de la integración con TMDB.

## ¿Qué vamos a hacer?
1. Comenzar con la integración de la siguiente API externa.
2. Continuar con las tareas asignadas a la Persona 2.
3. Realizar las pruebas necesarias para comprobar el funcionamiento de la nueva integración.

# 21/11/2026 (Sprint 4)

## ¿Qué hemos hecho?
1. Hemos continuado con la integración de TMDB para películas y series.
2. Hemos revisado cómo se almacenan las obras externas en Neon, evitando guardar información innecesaria.
3. Hemos corregido la identificación de las obras procedentes de TMDB.
4. Hemos adaptado las listas para que las obras externas abran sus fichas completas.

## ¿Qué vamos a hacer?
1. Comprobar el funcionamiento de las obras externas desde los favoritos.
2. Corregir los posibles problemas de navegación entre las distintas páginas.
3. Continuar con las tareas de integración de APIs.

# 18/11/2026 (Sprint 4)

## ¿Qué hemos hecho?

- Hemos creado una hoja de estilos común (`shelfie.css`) y un script compartido (`shelfie.js`) para unificar el diseño de la aplicación.
- Hemos diseñado el logotipo de Shelfie y lo hemos añadido a la barra de navegación y como icono de la pestaña.
- Hemos creado una barra de navegación común con enlaces al buscador y a las listas públicas.
- Hemos añadido un avatar de acceso rápido al perfil, con la foto del usuario o su inicial, y un botón de iniciar sesión cuando no hay sesión.
- Hemos mejorado el buscador: ahora busca al pulsar Intro, filtra al cambiar el tipo de obra y muestra las obras más recientes antes de buscar.
- Hemos corregido el buscador, que usaba una variable sin declarar y daba error al pedir sugerencias.
- Hemos añadido el endpoint `/explorar` para mostrar obras antes de buscar.
- Hemos mostrado los géneros y el año de la obra en la ficha técnica.
- Hemos sustituido el campo numérico de la valoración por 5 estrellas clicables.
- Hemos corregido que al guardar la valoración y la reseña se creaban registros duplicados: ahora se editan los existentes.
- Hemos escapado los textos que se muestran en el HTML para evitar la inyección de código.
- Hemos reducido consultas y datos: la obra y sus géneros se cargan en una sola consulta, las búsquedas se limitan a 50 resultados y las sugerencias esperan 250 ms antes de pedirse.
- Hemos hecho que la ficha de obra cargue estado, valoración, reseña, favoritos y listas en paralelo, y que el perfil se pida una sola vez.
- Hemos adaptado el diseño a móvil con una rejilla de una columna y estrellas más grandes.
- Hemos creado pruebas unitarias para `ObraService`.

## ¿Qué vamos a hacer?

- Vamos a probar todo desde la aplicación: búsqueda con Intro, obras recientes, géneros, estrellas, avatar y logo.
- Vamos a añadir la barra común y el estilo a `lista.html`, `creador.html`, `publicas.html` y `perfil.html`.
- Vamos a ejecutar las pruebas de rendimiento con Lighthouse y las herramientas de red del navegador.
- Vamos a probar la compatibilidad móvil y comprobar la interfaz con y sin sesión.
- Vamos a actualizar `SecurityConfig` para que `/sugerencias` y `/explorar` sean públicos.
- Vamos a revisar que las obras pendientes o rechazadas no aparezcan en el buscador.
- Vamos a preparar la demostración de las mejoras para la Sprint Review.
# 14/11/2026 (Sprint 4)

## ¿Qué hemos hecho?

1. Hemos completado la funcionalidad de registro de progreso de usuario sobre las obras.
2. Hemos ampliado la entidad de relación usuario\-obra para almacenar información de progreso.
3. Hemos añadido persistencia del progreso en la base de datos mediante una nueva columna específica.
4. Hemos implementado los métodos de servicio necesarios para guardar y consultar el progreso de una obra.
5. Hemos desarrollado endpoints REST para actualizar y recuperar el progreso asociado a un usuario y una obra.
6. Hemos integrado la funcionalidad de progreso dentro de la ficha individual de cada obra.
7. Hemos añadido un campo específico para introducir el progreso desde la interfaz de usuario.
8. Hemos implementado la carga automática del progreso previamente guardado al acceder a una obra.
9. Hemos desarrollado la actualización dinámica de las etiquetas de progreso según el tipo de contenido.
10. Hemos añadido textos específicos para libros (páginas leídas), series (episodios vistos), videojuegos (porcentaje completado) y películas (porcentaje visto).
11. Hemos incorporado placeholders adaptados a cada tipo de obra para mejorar la experiencia de usuario.
12. Hemos implementado la recuperación de todos los progresos asociados a un usuario.
13. Hemos desarrollado un endpoint para consultar el conjunto de progresos de un usuario.
14. Hemos realizado pruebas funcionales completas del sistema de progreso.
15. Hemos validado el correcto almacenamiento y recuperación de datos desde PostgreSQL.
16. Hemos corregido incidencias relacionadas con constructores, persistencia y sincronización entre frontend y backend.

## ¿Qué vamos a hacer?

1. Mostrar el progreso de las obras dentro del perfil de usuario.
2. Desarrollar la visualización agregada de los progresos registrados.
3. Implementar la historia de usuario H1.10 \- Estadísticas de actividad.
4. Calcular el número de libros completados por usuario.
5. Calcular el número de películas vistas por usuario.
6. Calcular el número de series completadas por usuario.
7. Calcular el número de videojuegos completados por usuario.
8. Implementar la obtención de géneros favoritos en función de la actividad registrada.
9. Crear los endpoints necesarios para consultar estadísticas personalizadas.
10. Diseñar el panel visual de estadísticas dentro del perfil de usuario.
11. Realizar pruebas funcionales y de integración sobre las estadísticas generadas.
12. Revisar posibles mejoras de usabilidad en la interfaz de perfil y seguimiento de progreso.
13. Resolver incidencias detectadas durante la implementación de progreso y estadísticas.
14. Preparar la demostración de las nuevas funcionalidades para la Sprint Review.

# 13/11/2026 (Sprint 4)

## ¿Qué hemos hecho?

1. Hemos completado la funcionalidad de listas públicas de usuarios.
2. Hemos añadido la visualización de listas públicas accesibles para cualquier usuario autenticado.
3. Hemos incorporado la información del creador y la descripción de cada lista pública.
4. Hemos implementado la búsqueda de listas públicas desde el buscador principal mediante un sistema de pestañas (Obras / Listas).
5. Hemos añadido autocompletado para la búsqueda de listas públicas.
6. Hemos implementado la posibilidad de compartir listas mediante URL y mediante las opciones nativas del navegador (WhatsApp, correo electrónico, Telegram, etc.).
7. Hemos desarrollado la funcionalidad de subida de obras por parte de los usuarios.
8. Hemos añadido los campos de autor y estado de validación a las obras.
9. Hemos implementado los endpoints para crear, editar y consultar el estado de validación de una obra.
10. Hemos creado la interfaz para subir nuevas obras desde la aplicación.
11. Hemos añadido acceso directo a la subida de obras desde el perfil del usuario.
12. Hemos implementado un sistema de validación de obras mediante moderadores.
13. Hemos creado los roles de usuario y moderador.
14. Hemos desarrollado la pantalla de revisión de obras pendientes de validación.
15. Hemos implementado las acciones de validar y rechazar obras.
16. Hemos añadido la visualización de los estados PENDIENTE, VALIDADA y RECHAZADA.
17. Hemos incorporado la descripción de las listas en el proceso de creación y edición.
18. Hemos mejorado la gestión y visualización de listas dentro del perfil de usuario.
19. Hemos realizado pruebas funcionales de todas las funcionalidades desarrolladas durante el sprint.
20. Hemos corregido incidencias relacionadas con la base de datos, la validación de obras y la gestión de listas.

## ¿Qué vamos a hacer?

1. Realizar una revisión completa de integración de todas las funcionalidades desarrolladas durante el sprint.
2. Comprobar el comportamiento de los permisos de usuario y moderador en diferentes escenarios.
3. Ejecutar pruebas manuales sobre las historias de usuario implementadas.
4. Verificar el correcto funcionamiento de las búsquedas y del autocompletado de listas y obras.
5. Revisar la interfaz de usuario para detectar posibles mejoras de usabilidad y presentación.
6. Resolver errores o incidencias que puedan detectarse durante las pruebas finales.
7. Preparar la demostración y documentación de las funcionalidades implementadas para la Sprint Review.
8. Queda acabar el criterio de aceptación de la historia 1.3, "Puedo editar información enviada".
9. Queda acabar el criterio de aceptación de la historia 8.1, "Puedo escribir una justificación" y "El autor recibe una notificación".

# 09/11/2026 (Sprint 3)
## ¿Qué hemos hecho?
1. Hemos desarrollado las historias de usuario 4.2 (Foto de perfil), 4.4 (Banner de perfil) y 4.5 (Historial de actividad reciente).
2. Hemos integrado el almacenamiento de imágenes para permitir la personalización del perfil.
3. Hemos realizado las pruebas unitarias de las funcionalidades desarrolladas, obteniendo resultados satisfactorios.
4. Hemos comprobado el funcionamiento de la foto de perfil desde la aplicación.

## ¿Qué vamos a hacer?
1. Comprobar el funcionamiento del banner y del historial de actividad desde la aplicación.
2. Revisar la integración de las funcionalidades desarrolladas con el trabajo del resto del equipo.
3. Continuar con la revisión y cierre del Sprint 3.

# 08/11/2026 (Sprint 3)
## ¿Qué hemos hecho?
1. Completar historia de usuario 3.1 (Ficha del creador)
2. Completar historia de usuario 3.2 (Filmografía/Bibliografía)
3. Crear pruebas unitarias relacionadas con los creadores y sus fichas técnicas. 
4. Revisar las historias de usuario y la gestión de riesgos de cara a la revisión de calidad. 
5. Añadir nuevos autores y obras a la base de datos para así poder mostrar desde la página web las nuevas funcionalidades añadidas al realizar las historias de usuario 3.1 y 3.2.

## ¿Qué vamos a hacer?
1. Seguir revisando las historias de usuario y la gestión de riesgos de cara a la revisión técnica. 
2. Continuar con el desarrollo del sprint 3. 


# 07/11/2026 (Sprint 3)
## ¿Qué hemos hecho?
1. Hemos creado las pruebas unitarias de todo el código que teníamos ya al inicio del sprint.
2. Hemos comenzado a desarrollar la historia de usuario 3.1 (Ficha del creador).
3. Hemos revisado las historias de usuario y la gestión de riesgos, de cara a la revisión de calidad.

## ¿Qué vamos a hacer?
1. Vamos a terminar con el desarrollo de la historia de usuario 3.1.
2. Continuar con el desarrollo del sprint 3. 


# 28/10/2026

## ¿Qué hemos hecho?

1. Hemos creado el backend del perfil de usuario, de favoritos y de listas personalizadas.
2. Hemos creado el frontend del perfil y de las listas.
3. Hemos ampliado el catálogo de la base de datos compartida con 24 obras nuevas.

## ¿Qué vamos a hacer?
1. Vamos a añadir un enlace a "Mi perfil" en la navegación (`search.html` y `work.html`).

# 27/10/2026

## ¿Qué hemos hecho?

1. Hemos comprobbado el correcto arranque de la aplicación con Java y la conexión exitosa con la base de datos PostgreSQL alojada en Neon.
2. Hemos implementado los endpoints para consultar y actualizar el estado de una obra por usuario.
3. Hemos adaptado las entidades correspondientes (como Valoración o Resena, por ejemplo) para poder asociarlas a los usuarios.
4. Hemos actualizado los formularios frontend de valoraciones y reseñas para incluir el identificador de usuario.

## ¿Qué vamos a hacer?

1. Vamos a probar todas las funcionalidades desde la interfaz web.
2. Vamos a integrar el estado de cada obra en las listas y la actividad (valoraciones y reseñas).
3. Vamos a realizar más pruebas de integración para verificar que todo funcione correctamente con la base de datos.

# 26/10/2026

## ¿Qué hemos hecho?
- Revisar la implementación actual del buscador y la estructura del backend relacionada con las obras.
- Implementar los filtros por tipo de obra en el backend (Se modificaron ObraRepository, ObraService y ObraController).
- Actualizar el frontend (search.html) para añadir un selector de tipo de obra.
- Insertar obras de prueba en la base de datos para validar el funcionamiento del buscador.
- Realizar pruebas de búsqueda por título, por tipo y combinando ambos filtros.

## ¿Qué vamos a hacer?
- Implementar la historia **H2.4 - Autocompletado**.
- Crear un endpoint que devuelva sugerencias de títulos mientras el usuario escribe.
- Modificar "search.html" para mostrar sugerencias dinámicamente bajo la barra de búsqueda.
- Permitir acceder directamente a la ficha técnica al pulsar una sugerencia.
- Realizar pruebas funcionales del autocompletado.
- Integrar los cambios y subirlos al repositorio.

# 25/10/2026
## ¿Qué hemos hecho?
- Hemos implementado el registro de nuevos usuarios en Shelfie.
- Hemos configurado el almacenamiento de las cuentas en la base de datos común.
- Hemos añadido la protección de las contraseñas de los usuarios.
- Hemos implementado el envío automático de correos de verificación.
- Hemos añadido enlaces para confirmar el correo electrónico al registrarse.
- Hemos comprobado que las cuentas se activan correctamente al verificar el correo.
- Hemos implementado el inicio de sesión con correo y contraseña.
- Hemos añadida la opción de cerrar sesión.
- Hemos configurado el sistema para mantener la sesión iniciada.
- Hemos impedido el acceso a usuarios que todavía no han verificado su correo.
- Hemos realizado pruebas con diferentes usuarios para comprobar el registro y el acceso.
- Hemos comprobado que los usuarios registrados pueden iniciar y cerrar sesión correctamente.
- Hemos organizado los archivos modificados y añadidos durante el desarrollo.
- Hemos subido los cambios a GitHub para compartirlos con el equipo.

## ¿Qué vamos a hacer?
- Comprobar que todos los cambios funcionan desde la versión subida a GitHub.
- Configurar el proyecto en los ordenadores de los demás compañeros.
- Comprobar que todos podemos acceder a la misma base de datos.
- Realizar pruebas del registro y del inicio de sesión en otros equipos.
- Continuar con las siguientes historias de usuario.

# 23/10/2026
## ¿Qué hemos hecho?
1. Hemos configurado una base de datos PostgreSQL compartida en Neon para el proyecto.
2. Hemos conectado correctamente el proyecto de Spring Boot en Eclipse con la base de datos de Neon mediante JDBC.
3. Hemos solucionado los problemas de conexión provocados por el bloqueo del puerto 5432 en la red Wi-Fi.
4. Hemos configurado las credenciales mediante variables de entorno (DB_USER y DB_PASSWORD) para evitar incluirlas en el código y en GitHub.
5. Hemos comprobado que la aplicación arranca correctamente y que Hibernate crea las tablas correspondientes en Neon.

## ¿Qué vamos a hacer?
1.Configurar la conexión a Neon en los Eclipse de todos los integrantes del equipo.
2.Configurar pgAdmin 4 en cada ordenador para poder consultar y gestionar la base de datos compartida.
3.Comprobar que todos los integrantes pueden acceder correctamente a las mismas tablas y datos.
4.Realizar pruebas de inserción, modificación y consulta de datos desde diferentes ordenadores para verificar que la base de datos funciona de forma compartida.

# 18/10/2026

## ¿Qué hemos hecho?
1. Hemos modificado ObraService para adecuarlo a los cambios hechos en el código.
2. Hemos implementado el endpoint para cambiar el estado de una obra.

## ¿Qué vamos a hacer?

1. Vamos a ampliar la información visible de cada obra.
2. Vamos a conectar conn PostgreSQL para que los datos se mantengan al cerrar la aplicación.

# 17/10/2026
## ¿Qué hemos hecho?
1. Hemos instalado y configurado PostgreSQL para el proyecto, creando la base de datos goodreadsplus y conectándola correctamente con Spring Boot.
2. Hemos creado el modelo de datos de las obras mediante la entidad Obra, además de los enumerados TipoObra y los géneros de las obras.
3. Hemos creado el repositorio ObraRepository usando JPA para poder acceder a las obras almacenadas en la base de datos.
4. Hemos migrado el servicio de obras para que deje de utilizar listas en memoria y empiece a trabajar con PostgreSQL.
5. Hemos implementado el endpoint de búsqueda por título utilizando consultas sobre la base de datos y búsquedas parciales mediante Spring Data JPA.
6. Hemos solucionado distintos errores de configuración y mapeo en Spring Boot, incluyendo conflictos entre controladores y rutas duplicadas.
7. Hemos creado la página search.html con una barra de búsqueda que consulta el backend mediante peticiones HTTP.
8. Hemos implementado la página de resultados para mostrar las obras encontradas y la información básica de cada una.
9. Hemos añadido enlaces desde los resultados de búsqueda hacia la ficha de cada obra para facilitar la navegación dentro de la aplicación.
10. Hemos realizado pruebas del buscador comprobando búsquedas sin resultados, coincidencias parciales y resultados múltiples.
11. Hemos revisado el modelo de datos y detectado que los estados, valoraciones y reseñas deben estar asociados a cada usuario en lugar de a la obra, preparando el sistema para futuras funcionalidades de usuarios.


## ¿Qué vamos a hacer?
1. Vamos a mejorar la ficha técnica de las obras para mostrar más información y cambiar mismo estilo visual utilizado en el buscador.
2. Vamos a seguir adaptando el modelo de datos para que los estados, valoraciones y reseñas sean personales para cada usuario que inicie sesión.
3. Vamos a revisar los datos almacenados en PostgreSQL y completar las descripciones e información de prueba de las obras.
4. Vamos a terminar la integración entre buscador, fichas técnicas y resto de funcionalidades de la plataforma.
5. Vamos a realizar más pruebas de integración para validar el funcionamiento conjunto de la base de datos, backend y frontend.

# 14/10/2026
## ¿Qué hemos hecho?
1. Hemos desarrollado las funcionalidades de valoraciones por estrellas (H1.4) y reseñas (H1.5).
2. Hemos creado las entidades Valoracion y Reseña y sus correspondientes repositorios, servicios y controladores.
3. Hemos implementado los métodos para crear, consultar, editar y eliminar valoraciones y reseñas.
4. Hemos añadido la validación de las puntuaciones y el límite de 200 palabras para las reseñas.
5. Hemos relacionado las valoraciones y reseñas con el ID de cada obra.
6. Hemos creado la interfaz web para valorar obras mediante estrellas y escribir reseñas.
7. Hemos implementado la carga de valoraciones y reseñas existentes, así como su modificación y eliminación desde la interfaz.
8. Hemos realizado pruebas manuales para comprobar que las funcionalidades funcionan correctamente.
10. Hemos solucionado los errores encontrados durante el desarrollo.

## ¿Qué vamos a hacer?
1. Comprobar la integración de las valoraciones y reseñas con el resto de funcionalidades del proyecto.
2. Realizar pruebas adicionales para detectar posibles errores.
3. Corregir las incidencias que puedan aparecer durante la integración.

# 07/10/2026
## ¿Qué hemos hecho?
1. Hemos creado los paquetes sobre los que trabajaremos durante todo el proyecto.
2. Hemos creado una clase para el dto.
3. Hemos creado una clase de control para comprobar que funciona el dto.

## ¿Qué vamos a hacer?
1. Hay que crear las entidades obra, usuario, reseña y recomendación.
2. Conectarlo al postgre.
3. Crear las tablas y guardar los datos.

# 06/10/2026
## ¿Qué hemos hecho?
1. Hemos presentado el proyecto en clase y hemos recibido el feedback del profesor. 
2. Hemos creado nuevas historias de usuario para que el proyecto no se quede tan pequeño.
3. Hemos añadido las nuevas historias de usuario en el backlog del kanban y hemos marcado como completadas las tareas que se terminaron la semana pasada.
4. Hemos metido el proyecto en git para que todos podamos tener acceso al código.
5. Hemos hecho el primer Sprint Planning.

## ¿Qué vamos a hacer?
1. Vamos a ayudarnos de la IA para dividir las tareas en este primer Sprint.
2. Vamos a definir mejor las tareas del Sprint Planning, poniendo dependencias y tamaños.
3. Vamos a empezar a poner las primeras líneas de código, intentando familiarizarnos con las tecnologías.
