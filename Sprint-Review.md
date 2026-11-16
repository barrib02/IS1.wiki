# Sprint 1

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

### H1.4 - Valoraciones
Se han comenzado los trabajos para almacenar valoraciones asociadas a las obras y usuarios.
Se dispone de la estructura base necesaria para gestionar las valoraciones dentro de la aplicación.

## Funcionalidades no completadas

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

## Objetivo del sprint

Completar las funcionalidades de interacción de los usuarios con las obras mediante la gestión de estados, valoraciones y reseñas, además de ampliar las capacidades de búsqueda e integración entre el backend y la base de datos.

## Funcionalidades completadas

### H1.1 - Gestión de estados de obras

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