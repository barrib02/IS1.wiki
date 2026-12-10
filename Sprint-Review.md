# Sprint 1

| Historia | Planificada | Resultado |
|---|---|---|
| H2.2 Buscador unificado | Sí | Completada |
| H1.2 Ficha técnica | Sí | Completada |
| H1.4 Valoraciones | Sí | Parcial (solo la estructura base) |
| H1.1 Estados | Sí | No completada |

## Objetivo del sprint 
Implementar las funcionalidades principales relacionadas con la gestión y búsqueda de obras, incluyendo la persistencia de datos en PostgreSQL y la creación de endpoints para acceder a la información desde el frontend.

## Funcionalidades completadas

### H2.2 - Buscador unificado
Se ha desarrollado una primera versión funcional del buscador que permite:
- Buscar obras por título.
- Obtener resultados almacenados en la base de datos.
- Acceder desde los resultados a la información detallada de cada obra.
- Integrar la búsqueda mediante endpoints REST y persistencia en PostgreSQL.

### H1.2 - Ver ficha técnica de una obra
Se ha implementado la obtención de información detallada de una obra mediante su identificador. La ficha técnica permite mostrar:
- Información general de la obra.
- Autores, creadores o información relacionada.
- Datos almacenados en la base de datos asociados a la obra.
Se ha desarrollado el endpoint necesario para recuperar la información desde el backend.

**Persistencia de datos**
Durante el Sprint se ha realizado:
- Configuración de PostgreSQL.
- Integración de PostgreSQL con Spring Boot.
- Creación de entidades y repositorios JPA.
- Generación y validación de tablas en la base de datos.
- Pruebas de lectura y escritura de información.

## Funcionalidades no completadas

### H1.4 - Valoraciones (avance parcial)
Se han comenzado los trabajos para almacenar valoraciones asociadas a las obras y usuarios.
Se dispone de la estructura base necesaria para gestionar las valoraciones dentro de la aplicación.

### H1.1 - Gestión de estados
Durante la implementación surgió una incidencia de diseño importante: inicialmente, se planteó almacenar el estado de una obra directamente dentro de la entidad Obra. Sin embargo, durante el desarrollo se detectó que el estado no debía pertenecer a la obra, sino a la relación entre un usuario y una obra.

Por tanto, el estado no puede ser único para toda la obra.

Como consecuencia:
- Parte del código desarrollado inicialmente tuvo que descartarse.
- Fue necesario rediseñar el modelo de datos.
- Se creó una nueva entidad denominada EstadoObraUsuario, cuyo objetivo es enlazar usuarios y obras permitiendo que cada usuario tenga su propio estado para cada obra.

Aunque la estructura principal ya está diseñada, la funcionalidad no quedó completamente terminada dentro del Sprint.

## Incidencias encontradas
**Rediseño del sistema de estados**

La principal incidencia del Sprint fue no haber identificado durante la planificación que los estados debían ser personales para cada usuario.

Esto provocó:
- Revisión del modelo de datos.
- Eliminación de parte del código previamente implementado.
- Creación de la nueva entidad EstadoObraUsuario.
- Retraso en la finalización de la funcionalidad de gestión de estados.

No obstante, esta incidencia permitió definir una solución más escalable y coherente con los requisitos de la aplicación.

## Conclusión
El Sprint ha permitido construir la base técnica de la aplicación, especialmente en lo referente al backend y la persistencia de datos. Aunque la funcionalidad de estados no pudo completarse debido a un problema de diseño detectado durante el desarrollo, se ha identificado una solución adecuada mediante la entidad EstadoObraUsuario, que servirá como base para completar esta funcionalidad durante el siguiente Sprint. La mayor parte de la infraestructura necesaria para el PMV ya se encuentra implementada y operativa.

# Sprint 2

| Historia | Resultado |
|---|---|
| H1.1 Estados | Completada |
| H1.4 Valoraciones | Completada |
| H1.5 Reseñas | Completada |
| H2.2 Mejora del buscador | Completada |
| Mejoras avanzadas de interfaz | No completadas |

## Objetivo del sprint

Completar las funcionalidades de interacción de los usuarios con las obras mediante la gestión de estados, valoraciones y reseñas, además de ampliar las capacidades de búsqueda e integración entre el backend y la base de datos.

## Funcionalidades completadas

### H1.1 - Gestión de estados de obras

*Esta historia se reabrió en el Sprint 4 para adaptar los estados según el tipo de obra.*

Se ha completado la funcionalidad de gestión de estados personalizados para cada usuario.

La funcionalidad permite:

- Asociar un estado específico a cada usuario para una obra concreta.
- Consultar el estado actual de una obra.
- Modificar el estado cuando el usuario lo desee.
- Persistir la información de forma independiente para cada usuario.

La implementación se ha realizado utilizando la entidad `EstadoObraUsuario`, diseñada durante el Sprint anterior.

### H1.4 - Valoraciones

Se ha implementado el sistema de valoraciones de obras.

La funcionalidad permite:

- Registrar valoraciones asociadas a usuarios y obras.
- Consultar las valoraciones almacenadas.
- Persistir la información en la base de datos.
- Integrar la funcionalidad con el resto de entidades del sistema.

### H1.5 - Reseñas

Se ha desarrollado una primera versión funcional del sistema de reseñas.

La funcionalidad permite:

- Crear reseñas asociadas a una obra.
- Consultar las reseñas existentes.
- Almacenar la información de forma persistente.
- Relacionar las reseñas con los usuarios correspondientes.

### H2.2 - Mejora del buscador unificado

Se ha ampliado la funcionalidad del buscador desarrollada en el Sprint anterior.

Las mejoras implementadas incluyen:

- Filtrado de obras por tipo.
- Optimización de las consultas realizadas sobre la base de datos.
- Mejora de la obtención de resultados.
- Verificación de la funcionalidad mediante pruebas de integración.

## Funcionalidades no completadas

### Mejoras avanzadas de interfaz y experiencia de usuario

Aunque las funcionalidades principales se encuentran operativas, algunas mejoras visuales y de experiencia de usuario previstas inicialmente no pudieron completarse dentro del Sprint.

Entre ellas:

- Refinamiento de determinadas vistas.
- Mejoras de usabilidad en formularios.
- Ajustes visuales de integración entre funcionalidades.

Estas tareas se trasladarán al siguiente Sprint.

## Incidencias encontradas

### Integración entre estados, valoraciones y reseñas

Durante el desarrollo aparecieron incidencias relacionadas con la integración de las nuevas funcionalidades.

Esto provocó:

- Ajustes en algunas relaciones entre entidades.
- Modificaciones en repositorios y servicios ya implementados.
- Realización de pruebas adicionales para validar la persistencia de los datos.

No obstante, las incidencias fueron resueltas dentro del Sprint y las funcionalidades quedaron operativas.

### Problemas técnicos

Uno de los miembros del equipo no ha dispuesto de un ordenador portátil operativo durante parte del sprint, lo que ha impedido avanzar en las tareas asignadas relacionadas con la mejora y rediseño del frontend de la aplicación.

- No se han podido implementar las mejoras visuales previstas para la interfaz de usuario.
- Parte de los objetivos planificados para el sprint han quedado pendientes.

### Falta de pruebas unitarias.

Durante la planificación inicial del sprint no se contempló la realización de pruebas unitarias dentro de las tareas estimadas. Como consecuencia, el equipo centró sus esfuerzos en el desarrollo de funcionalidades y no se reservaron recursos ni tiempo suficiente para implementar y ejecutar dichas pruebas.

- La cobertura de pruebas del proyecto es inferior a la prevista.
- Algunas funcionalidades no han sido validadas mediante pruebas automatizadas.
- Existe un mayor riesgo de que aparezcan errores en futuras integraciones o modificaciones.

## Conclusión

El Sprint 2 ha permitido completar funcionalidades fundamentales para el Producto Mínimo Viable, especialmente aquellas relacionadas con la interacción de los usuarios con las obras. Se ha finalizado la gestión de estados personalizados, así como los sistemas de valoraciones y reseñas, además de ampliar la funcionalidad del buscador. Aunque surgieron dificultades durante la integración de las distintas funcionalidades, estas pudieron resolverse satisfactoriamente. El resultado es una aplicación más completa, con una mayor capacidad de personalización para los usuarios y una base sólida para continuar desarrollando nuevas funcionalidades en los siguientes Sprints.

# Sprint 3

## Objetivo del sprint

Desarrollar una versión más completa de la plataforma, incorporando una parte social (listas públicas y compartir), la subida de obras por parte de los autores, el seguimiento del progreso, las fichas de creadores y un perfil más personalizable.

De las 10 historias planificadas, 7 se han completado con todos sus criterios de aceptación, 2 han quedado parcialmente hechas y 1 no se ha podido terminar. Además, se ha avanzado en la H8.1, que no estaba planificada pero era necesaria para la H1.3.

## Funcionalidades completadas

### H2.6 - Listas públicas

Los usuarios ya pueden consultar las listas públicas de otras personas desde el buscador principal.

La funcionalidad permite:

- Alternar entre las pestañas Obras y Listas en el buscador.
- Ver quién creó cada lista y su descripción.
- Abrir las fichas de las obras que contiene la lista.
- Usar el autocompletado al buscar listas públicas.

### H7.5 - Compartir listas

Se puede compartir cualquier lista pública con otras personas.

La funcionalidad permite:

- Acceder a cada lista mediante una URL única que se puede copiar.
- Compartirla con las opciones nativas del navegador (WhatsApp, correo electrónico, Telegram, etc.).
- Mantener la configuración de privacidad de la lista al compartirla.

### H3.1 - Ficha de creador

Desde la ficha de una obra se puede acceder a la página de su creador.

La funcionalidad permite:

- Pulsar el nombre del creador, que ahora es un enlace.
- Ver su fotografía y su biografía.
- Consultar sus obras relacionadas.

### H3.2 - Filmografía/Bibliografía

La ficha del creador recoge toda su trayectoria.

La funcionalidad permite:

- Ver sus obras ordenadas por año y agrupadas por tipo de contenido.
- Destacar las tres obras más relevantes.
- Acceder a la ficha de cada obra mediante enlaces.

### H4.2 - Foto de perfil

Los usuarios pueden personalizar su imagen de perfil. Para ello se ha integrado el almacenamiento de imágenes.

La funcionalidad permite:

- Subir una imagen y cambiarla más adelante.
- Ver la imagen en el perfil.

### H4.4 - Banner de perfil

Se ha añadido la posibilidad de personalizar la cabecera del perfil.

La funcionalidad permite:

- Subir una imagen de banner y sustituirla cuando se quiera.
- Verla en la parte superior del perfil.

### H4.5 - Actividad reciente

El perfil muestra un resumen de las últimas acciones del usuario.

La funcionalidad permite:

- Consultar las últimas valoraciones, reseñas y obras completadas.
- Ver la información ordenada cronológicamente.

### Mejoras adicionales

Además de lo planificado, se ha añadido la descripción de las listas en su creación y edición, y se ha mejorado la gestión y visualización de las listas dentro del perfil. También se han escrito pruebas unitarias de todo el código existente al inicio del sprint y de las nuevas funcionalidades, y se han realizado pruebas funcionales de todo lo desarrollado.

## Funcionalidades no completadas

### H1.3 - Subir obra (parcialmente completada)

Se ha desarrollado el sistema para que los autores suban sus obras, pero no se ha cerrado por completo.

Lo que ya funciona:

- Crear una ficha nueva, que queda en estado PENDIENTE de validación.
- Consultar el estado de validación (PENDIENTE, VALIDADA o RECHAZADA).
- Acceder a la subida de obras directamente desde el perfil.

Lo que falta:

- El criterio "Puedo editar la información enviada".

### H1.8 - Registrar progreso (parcialmente completada)

El registro de progreso funciona, pero todavía no se muestra en el perfil del usuario.

Lo que ya funciona:

- Registrar páginas leídas en libros, episodios vistos en series y porcentaje completado en videojuegos. También se ha extendido a películas (porcentaje visto), algo que no figuraba en los criterios.
- Guardar el progreso en PostgreSQL y cargarlo automáticamente al abrir la obra.
- Adaptar las etiquetas y los placeholders al tipo de contenido.
- Actualizar y consultar el progreso mediante endpoints REST, incluido uno que devuelve todos los progresos de un usuario.

Lo que falta:

- El criterio "El progreso se muestra en mi perfil".

### H8.1 - Validación de obras (parcialmente completada, no planificada)

Esta historia no estaba prevista para el sprint, pero la H1.3 la necesita para que las obras puedan validarse.

Lo que ya funciona:

- Los roles de usuario y moderador.
- La pantalla de revisión de obras pendientes.
- Las acciones de aprobar y rechazar obras.

Lo que falta:

- El criterio "Puedo escribir una justificación".
- El criterio "El autor recibe una notificación".

### H1.10 - Estadísticas de actividad

Todavía no se cumple ninguno de sus criterios. Lo único disponible es la estructura de progreso y el endpoint que recupera todos los progresos de un usuario, que servirán de base para los cálculos.

Queda pendiente:

- Calcular el número de películas vistas y de libros leídos.
- Calcular las series y los videojuegos completados.
- Obtener los géneros favoritos.
- Filtrar las estadísticas por periodo temporal.
- Diseñar el panel visual de estadísticas.

### Mejoras técnicas y de usabilidad

*Aplazadas al Sprint 4, donde se hicieron (ver daily del 18/11/2026).*

No se ha podido avanzar en la búsqueda al pulsar Intro, en mostrar obras antes de buscar, en los géneros dentro de las fichas, en las valoraciones con estrellas visuales, en el avatar de acceso rápido, en el logotipo ni en la optimización de rendimiento y la compatibilidad móvil.

### Ampliación automática del catálogo

No se ha implementado la importación desde APIs externas. El catálogo solo ha crecido de forma manual, con nuevos autores y obras para poder mostrar las funcionalidades desarrolladas.

## Incidencias encontradas

### Errores en las entidades y la persistencia

Al ampliar el modelo aparecieron errores en los constructores de las entidades y fue necesario ajustar la persistencia en PostgreSQL al añadir la nueva columna de progreso.

### Sincronización entre frontend y backend

Hubo problemas de sincronización al guardar y cargar el progreso de una obra.

### Otras incidencias

También se corrigieron fallos puntuales en la base de datos, en la validación de obras y en la gestión de listas.

Todas las incidencias se resolvieron dentro del sprint.

## Conclusión

El Sprint 3 deja el producto con una capa social (listas públicas y compartir), perfiles personalizables, fichas de creador completas y un seguimiento de progreso que ya funciona. Todas las historias cerradas por completo son de tamaño Pequeño o Mediano, mientras que las Grandes (H1.3, H1.8 y H1.10) han quedado parciales o sin terminar. Para el Sprint 4 queda cerrar la edición de obras, mostrar el progreso en el perfil, completar el flujo de validación de la H8.1 y desarrollar las estadísticas de la H1.10.

# Sprint 4

## Objetivo del sprint

Completar las funcionalidades pendientes relacionadas con las estadísticas, los perfiles, la actividad de usuario, el progreso, la moderación y las funcionalidades sociales, dejando Shelfie prácticamente terminada para el último sprint.

Además, se ha trabajado en la ampliación automática del catálogo mediante la integración de APIs externas, la mejora del diseño de la aplicación y el desarrollo de recomendaciones de obras y creadores.

Se han completado las 14 historias de usuario incluidas en el reparto de trabajo, entre ellas la H2.4 y la H3.3, que inicialmente solo estaba previsto dejar avanzadas. También se han recuperado numerosas mejoras técnicas y visuales que quedaron pendientes durante el Sprint 3.

## Funcionalidades completadas

### H1.3 - Editar obra enviada

Se ha completado la funcionalidad de subida de obras iniciada durante el Sprint 3, permitiendo a los autores modificar la información de sus obras.

La funcionalidad permite:

- Editar la información de las obras enviadas.
- Modificar los géneros asociados a una obra.
- Enviar nuevamente las obras modificadas al proceso de validación.

### H1.8 - Registrar progreso

Se ha completado el sistema de seguimiento del progreso de los usuarios en las diferentes obras.

La funcionalidad permite:

- Registrar las páginas leídas de un libro.
- Registrar la temporada actual de una serie.
- Registrar el capítulo actual de una serie.
- Validar las temporadas y los episodios reales mediante la API de TMDB.
- Consultar el progreso de las obras desde el perfil del usuario.

### H1.10 - Estadísticas de actividad

Se ha incorporado un apartado de estadísticas que permite a los usuarios consultar información sobre su actividad en Shelfie.

La funcionalidad permite:

- Consultar el número de películas vistas.
- Consultar el número de libros leídos.
- Identificar los géneros favoritos del usuario.
- Filtrar las estadísticas por periodo temporal.

### H1.11 - Exportar datos

Los usuarios pueden exportar la información asociada a su actividad en la plataforma.

La funcionalidad permite:

- Exportar las listas del usuario.
- Exportar las valoraciones realizadas.
- Exportar las reseñas publicadas.
- Descargar un archivo con los datos exportados.

### H2.4 - Obras similares

Las fichas de las obras incorporan un apartado de recomendaciones que permite descubrir contenido relacionado con la obra consultada.

La funcionalidad permite:

- Consultar obras similares mediante un desplegable.
- Obtener recomendaciones basadas en géneros y creadores.
- Consultar los géneros que tienen en común las obras recomendadas.
- Acceder directamente a la ficha de cada recomendación.
- Mostrar un mínimo de cinco recomendaciones.
- Obtener recomendaciones tanto del catálogo de Shelfie como de las APIs externas.
- Incluir las obras subidas por la comunidad en las recomendaciones.

### H3.3 - Creadores relacionados

Se ha ampliado la información de las fichas de creadores para facilitar el descubrimiento de otros autores, directores y desarrolladores.

La funcionalidad permite:

- Consultar los creadores relacionados mediante un desplegable.
- Mostrar los géneros que tienen en común.
- Consultar los proyectos compartidos y los colaboradores frecuentes.
- Acceder directamente a las fichas de otros creadores.
- Buscar creadores desde el buscador principal.
- Obtener resultados del catálogo de Shelfie y de las APIs externas.

### H4.5 - Historial de actividad

Se ha ampliado el apartado de actividad del perfil para recoger las acciones realizadas por el usuario.

La funcionalidad permite:

- Consultar la actividad reciente.
- Mostrar los cambios de estado de las obras.
- Consultar las valoraciones realizadas.
- Consultar las reseñas publicadas.
- Mostrar las actividades ordenadas cronológicamente.

### H4.6 - Nombre de usuario

Se ha incorporado la posibilidad de gestionar el nombre de usuario dentro de Shelfie.

La funcionalidad permite:

- Disponer de un nombre de usuario único.
- Modificar el nombre de usuario.
- Validar su disponibilidad.
- Actualizar el nombre de usuario en toda la aplicación.

### H5.3 - Privacidad del perfil

Los usuarios pueden configurar la visibilidad de su perfil.

La funcionalidad permite:

- Configurar el perfil como público.
- Configurar el perfil como privado.
- Configurar el perfil para que sea visible únicamente para amigos.
- Mantener la configuración de privacidad entre sesiones.

### H6.3 - Recuperar contraseña

Se ha incorporado un sistema de recuperación de contraseña para los usuarios que hayan perdido el acceso a su cuenta.

La funcionalidad permite:

- Solicitar la recuperación de la contraseña.
- Generar un enlace de recuperación mediante un token.
- Establecer una nueva contraseña.
- Limitar la validez temporal del enlace de recuperación.

### H7.1 - Seguir usuarios

Se ha incorporado un sistema de seguimiento entre usuarios, ampliando la parte social de Shelfie.

La funcionalidad permite:

- Seguir a otros usuarios.
- Dejar de seguir a un usuario.
- Consultar los seguidores.
- Consultar los usuarios seguidos.

### H7.3 - Comentarios en reseñas

Los usuarios pueden interactuar con las reseñas publicadas por otras personas.

La funcionalidad permite:

- Publicar comentarios en las reseñas.
- Editar los comentarios propios.
- Eliminar los comentarios propios.
- Notificar al autor de la reseña.

### H7.4 - Me gusta en reseñas

Se ha incorporado un sistema de interacción con las reseñas mediante me gusta.

La funcionalidad permite:

- Dar me gusta a una reseña.
- Retirar un me gusta.
- Actualizar el contador de me gusta.
- Notificar al autor de la reseña.

### H8.1 - Moderación de obras

Se ha completado el sistema de moderación de obras iniciado durante el Sprint 3.

La funcionalidad permite:

- Consultar las obras pendientes de validación.
- Aprobar o rechazar las obras enviadas por los autores.
- Escribir una justificación de la decisión tomada.
- Notificar al autor el resultado de la validación.
- Revisar las obras modificadas que necesitan una nueva validación.

### Ampliación automática del catálogo

Se han integrado tres APIs externas para ampliar el catálogo de Shelfie:

- TMDB, para películas y series.
- Google Books, para libros.
- RAWG, para videojuegos.

La integración permite:

- Buscar obras externas desde el buscador principal.
- Consultar sus fichas con imágenes, descripciones, géneros y demás información disponible.
- Consultar las plataformas de disponibilidad de películas y series.
- Acceder a las fichas de las obras externas desde cualquier apartado de la aplicación.
- Utilizar las obras externas en las listas, los favoritos, las valoraciones, las reseñas y los perfiles.
- Obtener recomendaciones de obras y creadores.
- Comprobar posibles coincidencias antes de registrar nuevas obras.
- Validar las temporadas y los episodios reales de las series.

También se ha optimizado el almacenamiento de las obras externas en Neon, evitando guardar información innecesaria y reduciendo el consumo de espacio de la base de datos.

### Mejoras técnicas y de usabilidad

Se han recuperado las mejoras que quedaron pendientes en el Sprint 3 y se han incorporado otras nuevas:

- Creación de una hoja de estilos y un script compartidos.
- Diseño e incorporación del logotipo de Shelfie.
- Creación de una barra de navegación común.
- Incorporación de un avatar de acceso rápido al perfil.
- Búsqueda de obras al pulsar Intro.
- Aplicación automática de filtros al cambiar el tipo de obra.
- Visualización de obras recientes antes de realizar una búsqueda.
- Incorporación de los géneros y el año en las fichas técnicas.
- Sustitución de las valoraciones numéricas por estrellas interactivas.
- Incorporación de colores diferenciados en las etiquetas según el tipo de obra.
- Corrección de registros duplicados en valoraciones y reseñas.
- Optimización de las consultas a la base de datos.
- Mejora del rendimiento y de los tiempos de carga.
- Adaptación de la interfaz a dispositivos móviles.
- Mejora de la seguridad en la visualización de textos.
- Unificación del diseño de los diferentes apartados de la aplicación.

### Mejoras adicionales

Además de lo planificado, se han adaptado los estados de las obras según su tipo y se ha mejorado su visualización en los perfiles y las listas.

También se ha incorporado un selector de hasta cinco géneros en los formularios de subida y edición de obras, permitiendo que las obras de la comunidad formen parte del sistema de recomendaciones.

Se ha creado una rama de pruebas en Neon y se han realizado copias de seguridad para evitar comprometer la base de datos principal durante la integración de las APIs.

Asimismo, se han desarrollado pruebas unitarias y funcionales para comprobar las nuevas funcionalidades y su compatibilidad con las desarrolladas en sprints anteriores.

## Funcionalidades no completadas

Se han completado todas las historias de usuario asignadas durante la planificación del Sprint 4.

De cara al último sprint, quedan pendientes principalmente tareas de revisión y preparación de la entrega:

- Eliminar los datos de ejemplo restantes de la base de datos.
- Realizar una revisión conjunta de todas las funcionalidades.
- Realizar las pruebas de integración finales.
- Corregir los posibles errores detectados durante las pruebas.
- Revisar la consistencia visual de toda la aplicación.
- Preparar la aplicación para su entrega definitiva.

## Incidencias encontradas

### Integración de las APIs externas

La integración de TMDB, Google Books y RAWG ha sido una de las tareas más complejas del sprint debido a la gran cantidad de información que necesitábamos obtener, procesar y adaptar a Shelfie.

Cada API proporciona información con una estructura diferente, por lo que ha sido necesario adaptar los datos según el tipo de obra y las necesidades de la aplicación.

### Navegación y acceso a las obras externas

La incorporación de obras procedentes de las APIs ha requerido modificar diferentes funcionalidades desarrolladas en sprints anteriores.

Se han encontrado problemas en la identificación de las obras externas y en los enlaces a sus fichas desde diferentes apartados de la aplicación, especialmente desde los favoritos y las listas.

Ha sido necesario adaptar la navegación para que las obras externas puedan consultarse correctamente desde cualquier apartado de Shelfie, incluyendo los perfiles, las listas, los favoritos, el buscador y las recomendaciones.

### Almacenamiento en la base de datos

Debido a las limitaciones de almacenamiento del plan gratuito de Neon, ha sido necesario revisar qué información de las obras externas debía almacenarse de forma permanente.

Se ha adaptado el sistema para evitar almacenar información innecesaria y reducir la duplicación de obras, aprovechando los datos proporcionados por las APIs externas.

### Compatibilidad entre funcionalidades

La incorporación de las APIs externas y de las nuevas historias de usuario ha requerido revisar la compatibilidad con las funcionalidades desarrolladas en sprints anteriores.

También se han corregido errores relacionados con los perfiles, el buscador, las valoraciones y las reseñas.

Las incidencias identificadas durante el desarrollo se han ido resolviendo mediante pruebas y correcciones.

## Conclusión

El Sprint 4 ha supuesto un avance considerable en el desarrollo de Shelfie, completando las historias de usuario planificadas y ampliando el catálogo, las funcionalidades sociales, los perfiles, las estadísticas, las recomendaciones y la experiencia de usuario.

Uno de los mayores retos del sprint ha sido la integración de las APIs externas, debido a la gran cantidad de información que necesitábamos obtener y adaptar, así como a la necesidad de modificar las funcionalidades existentes para garantizar que las obras externas pudieran enlazarse correctamente con sus fichas desde cualquier apartado de la aplicación.

Además, se han completado las historias H2.4 y H3.3, que inicialmente solo estaba previsto dejar avanzadas, y se han recuperado las funcionalidades y mejoras técnicas que quedaron pendientes durante el Sprint 3.

A pesar de la complejidad de las tareas realizadas, se han alcanzado los objetivos establecidos en la planificación del sprint, dejando Shelfie prácticamente terminada.

De cara al Sprint 5, el trabajo se centrará principalmente en la revisión general de la aplicación, las pruebas de integración, la corrección de posibles errores, las últimas mejoras visuales y la preparación de la entrega definitiva.