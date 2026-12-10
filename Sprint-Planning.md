# Sprint 5 - Planificación
 
> **Product Backlog usado:** versión del 10/12/2026 (ver [Backlog](Backlog)), con el orden de las historias pendientes definido por el Product Owner. Las historias de este sprint aparecen en ese mismo orden de prioridad.
 
## Objetivo del Sprint
 
Terminar la plataforma por completo, dejándola estable y lista para la entrega. Se cierran todas las historias del backlog que faltaban y se añaden las mejoras finales:
 
- Tener una foto de perfil por defecto y la actividad reciente en pestañas.
- Subir obras con foto.
- Poder nombrar moderadores desde el panel de moderación.
- Buscar obras filtrando por idioma y ordenadas por parecido y popularidad.
- Cambiar el país para consultar la disponibilidad de las obras.
- Recibir recomendaciones personalizadas y consultar las tendencias.
- Recibir avisos de las notificaciones en el navegador, acceder directamente al contenido relacionado y configurar qué notificaciones se reciben.
- Reportar contenido inapropiado y suspender a los usuarios que incumplan las normas.
- Conseguir insignias, puntos de experiencia, niveles y logros por la actividad en la plataforma.
- Disfrutar de una interfaz más cuidada, con modo oscuro.
 
---
 
# Historias de Usuario Incluidas
 
## H1.3 - Subir obra
 
### Pendiente
 
- Añadir una foto al subir la obra.
 
---
 
## H4.2 - Foto de perfil
 
### Pendiente
 
- Foto de perfil por defecto si no se ha subido ninguna.
 
---
 
## H4.5 - Actividad reciente
 
### Pendiente
 
- Mostrar la actividad reciente en formato pestaña.
 
---
 
## H6.1 - Registro
 
### Pendiente
 
- Si no se puede enviar el correo de verificación, el correo no se guarda en la base de datos.
 
---
 
## H8.1 - Moderación de obras
 
### Pendiente
 
- Poder nombrar moderadores a otros usuarios desde el apartado de moderación.
 
---
 
## H2.1 - Disponibilidad en plataformas
 
### Pendiente
 
- Poder cambiar el país en la configuración para ver la disponibilidad en ese país.
 
---
 
## H2.5 - Recomendaciones por valoraciones
 
**Como usuario, quiero recibir recomendaciones basadas en mis valoraciones para descubrir contenido afín a mis gustos.**
 
- Se consideran mis valoraciones.
- Se consideran mis géneros favoritos.
- Las recomendaciones se recalculan cuando se registra nueva actividad relevante.
- Son accesibles desde la página principal.
 
---
 
## H2.9 - Ordenación de resultados
 
**Como usuario, quiero que los resultados de búsqueda se ordenen según su relevancia y popularidad para encontrar las obras que busco más fácilmente.**
 
- Se considera la similitud entre el título y el texto buscado.
- Se tiene en cuenta la popularidad de las obras en las APIs externas.
- Se considera la popularidad de las obras dentro de la plataforma.
- Se favorecen las obras en español cuando no se selecciona un idioma.
- Los resultados se ordenan automáticamente combinando estos criterios.
 
---
 
## H2.10 - Filtrado por idioma
 
**Como usuario, quiero filtrar las obras por idioma para encontrar contenido adaptado a mis preferencias lingüísticas.**
 
- Se puede seleccionar entre todos los idiomas, español e inglés.
- El filtro de idioma puede combinarse con el filtro por tipo de obra.
- Los libros se filtran según el idioma de la edición.
- La información de películas y series se adapta al idioma seleccionado cuando está disponible.
- Las sugerencias del buscador tienen en cuenta el idioma seleccionado.
- Los resultados se actualizan al modificar el filtro.
 
---
 
## H2.7 - Tendencias
 
**Como usuario, quiero consultar las tendencias del momento para descubrir contenido popular.**
 
- Existe una sección de tendencias.
- Las tendencias están separadas por tipo de obra.
- Puedo acceder a la ficha técnica desde la tendencia.
- Las tendencias se actualizan al menos una vez cada 24 horas.
 
---
 
## H5.1 - Configuración de notificaciones
 
**Como usuario, quiero configurar qué notificaciones recibo para evitar información irrelevante.**
 
- Puedo activar o desactivar notificaciones.
- Existen categorías configurables.
- Los cambios se guardan automáticamente.
- La configuración persiste entre sesiones.
 
---
 
## H5.2 - Notificaciones de interacción
 
### Pendiente
 
- Mostrar un aviso en el navegador (portátil) cuando llega una notificación.
- Al pulsar una notificación de comentario o me gusta, llevar a la reseña.
- Al pulsar una notificación de seguimiento o de solicitud de amistad, llevar al perfil del usuario.
- Notificar a quien envió una solicitud de amistad cuando la otra persona la acepta.
 
---
 
## H8.2 - Reportar contenido
 
**Como usuario, quiero reportar contenido inapropiado para contribuir a una comunidad segura.**
 
- Puedo seleccionar un motivo.
- El reporte queda registrado.
- Los moderadores pueden revisarlo.
- El sistema almacena su estado.
 
---
 
## H8.3 - Suspender usuarios
 
**Como administrador, quiero suspender usuarios que incumplen las normas para proteger la comunidad.**
 
- Puedo suspender una cuenta.
- Puedo restaurarla.
- Existe un historial de sanciones.
- Las cuentas suspendidas no pueden iniciar sesión.
 
---
 
## H9.1 - Insignias
 
**Como usuario, quiero conseguir insignias por mi actividad para aumentar mi motivación.**
 
- Existen al menos diez insignias predefinidas.
- Las insignias se conceden automáticamente cuando se cumplen sus requisitos.
- Las insignias se muestran en el perfil.
- El usuario recibe una notificación al desbloquear una insignia.
 
---
 
## H9.2 - Niveles de experiencia
 
**Como usuario, quiero disponer de un nivel de experiencia para visualizar mi participación en la plataforma.**
 
- El sistema asigna puntos por actividades definidas en la plataforma.
- Existe un nivel asociado a la cantidad de puntos acumulados.
- Se muestra el progreso hacia el siguiente nivel.
- Otros usuarios pueden consultar el nivel alcanzado.
 
---
 
## H9.3 - Logros
 
**Como usuario, quiero consultar mis logros desbloqueados para hacer seguimiento de mis objetivos dentro de la plataforma.**
 
- Existe una sección de logros.
- Los logros muestran su fecha de obtención.
- Los logros conseguidos se distinguen de los bloqueados.
- Puedo consultar los requisitos para conseguir cada logro.
 
---
 
## Mejoras de búsqueda
 
- Quitar la pestaña de usuarios del buscador.
- Primeras obras aparecidas: filtro por idioma de las obras de las APIs.
- Al buscar, mostrar las obras con el título más parecido o las más populares con ese título.
 
---
 
## Mejora visual
 
- Mejorar los espacios de la web.
- Añadir modo oscuro.
 
---
 
# Reparto del Trabajo
 
## Persona 1 - Experiencia, logros y moderadores
 
### Historias asignadas
 
- H9.2 Niveles de experiencia.
- H9.3 Logros.
- H8.1 Moderación de obras.
 
### Tareas
 
#### Experiencia
 
- Definir los puntos que da cada actividad (estado, valoración, reseña, lista, obra completada).
- Registrar y acumular los puntos de cada usuario.
- Calcular el nivel según los puntos acumulados.
- Mostrar el nivel y el progreso hacia el siguiente en el perfil.
- Permitir que otros usuarios consulten el nivel alcanzado.
- Crear un servicio común que avise de cada actividad (lo usan los puntos, las insignias y las recomendaciones). Hacerlo en los primeros días.
 
#### Logros
 
- Crear la sección de logros.
- Mostrar la fecha de obtención de cada logro.
- Distinguir los logros conseguidos de los bloqueados.
- Mostrar los requisitos de cada logro.
 
#### Gestión de moderadores
 
- Buscar un usuario desde el apartado de moderación.
- Darle y quitarle el rol de moderador.
- Permitir esta acción solo a moderadores o administradores.
 
#### Pruebas y documentación
 
- Pruebas de sus funcionalidades.
- Documentar sus funcionalidades.
 
---
 
## Persona 2 - Perfil, cuenta y tendencias
 
### Historias asignadas
 
- H4.2 Foto de perfil.
- H4.5 Actividad reciente.
- H6.1 Registro.
- H8.3 Suspender usuarios.
- H2.7 Tendencias.
 
### Tareas
 
#### Foto de perfil
 
- Imagen por defecto si no se ha subido ninguna.
- Usarla en la cabecera, en el perfil y junto a las reseñas.
 
#### Perfil
 
- Reorganizar el perfil en pestañas.
- Actividad reciente en formato pestaña.
- Dejar preparadas las pestañas de insignias, logros y nivel para la Persona 1 y la Persona 4.
 
#### Registro
 
- Si falla el envío del correo de verificación, no guardar el usuario ni el correo en la base de datos.
 
#### Suspensión de usuarios
 
- Suspender y restaurar cuentas desde el panel de administración.
- Historial de sanciones.
- Impedir el inicio de sesión a las cuentas suspendidas.
 
#### Tendencias
 
- Calcular las obras más populares por tipo.
- Actualizar las tendencias al menos una vez cada 24 horas.
- Sección de tendencias con enlace a la ficha técnica.
 
#### Pruebas y documentación
 
- Pruebas de sus funcionalidades.
- Documentar sus funcionalidades.
 
---
 
## Persona 3 - Buscador, recomendaciones y catálogo
 
### Historias asignadas
 
- Mejoras de búsqueda.
- H2.5 Recomendaciones por valoraciones.
- H2.1 Disponibilidad en plataformas.
- H2.9 - Ordenación de resultados según relevancia y popularidad.
- H2.10 - Filtrado de obras por idioma.
 
### Tareas
 
- Optimización del rendimiento del buscador y del sistema de recomendaciones mediante caché temporal, consultas simultáneas a las APIs externas y mejoras en el autocompletado.
 
#### Buscador
 
- Quitar la pestaña de usuarios, ponerla solo en el apartado "general".
- Ordenar los resultados por título más parecido y, en caso de empate, por más popular.
 
#### Idioma
 
- Añadir el campo idioma a la entidad Obra.
- Filtrar por idioma las obras de TMDB, Google Books y RAWG.
- Filtrar por idioma las obras del catálogo propio.
 
#### Recomendaciones
 
- Calcular recomendaciones a partir de las valoraciones y los géneros favoritos del usuario.
- Recalcularlas cuando se registre actividad relevante.
- Mostrarlas en la página principal.
 
#### Disponibilidad
 
- Añadir en la configuración un selector de país.
- Guardar el país elegido por el usuario.
- Mostrar la disponibilidad de las fichas según ese país.
 
#### Catálogo
 
- Comprobar que las obras externas guardan idioma y géneros.
 
#### Pruebas y documentación
 
- Pruebas de sus funcionalidades.
- Documentar sus funcionalidades.
 
---
 
## Persona 4 - Notificaciones e insignias
 
### Historias asignadas
 
- H5.1 Configuración de notificaciones.
- H5.2 Notificaciones de interacción.
- H9.1 Insignias.
 
### Tareas
 
#### Avisos en el navegador
 
- Mostrar un aviso en el navegador cuando llega una notificación.
- Pedir al usuario el permiso del navegador y guardar su respuesta.
- Comprobar las notificaciones nuevas de forma periódica.
 
#### Enlaces de las notificaciones
 
- Comentario o me gusta: llevar a la reseña.
- Seguimiento o solicitud de amistad: llevar al perfil del usuario.
- Insignia: llevar a las insignias del perfil.
- Marcar la notificación como leída al pulsarla.
 
#### Solicitudes de amistad
 
- Notificar a quien envió la solicitud cuando la otra persona la acepta.
 
#### Configuración de notificaciones
 
- Pantalla de configuración con categorías (comentarios, me gusta, seguidores, solicitudes de amistad, insignias, moderación).
- Activar y desactivar cada categoría.
- Activar y desactivar los avisos del navegador.
- Guardado automático y persistencia entre sesiones.
- Respetar la configuración al generar cada notificación.
 
#### Insignias
 
- Definir al menos diez insignias con sus requisitos.
- Concederlas automáticamente al cumplir los requisitos, sin duplicarlas.
- Mostrarlas en el perfil.
- Notificar al usuario al desbloquear una insignia.
 
#### Pruebas y documentación
 
- Pruebas de sus funcionalidades.
- Documentar sus funcionalidades.
 
---
 
## Persona 5 - Obras, reportes y diseño
 
### Historias asignadas
 
- H1.3 Subir obra.
- H8.2 Reportar contenido.
 
### Tareas
 
#### Obras
 
- Subida de foto de la obra (formato y tamaño limitados).
- Mostrar la foto en la ficha, en el buscador y en las listas.
 
#### Reportes
 
- Formulario de reporte con motivo.
- Registro del reporte y de su estado.
- Pantalla para que los moderadores los revisen.
 
#### Diseño
 
- Mejorar los espacios de toda la web.
- Añadir modo oscuro:
  - Variables de color en la hoja de estilos común.
  - Botón para cambiar de modo.
  - Guardar la preferencia del usuario.
- Revisión de consistencia de interfaz.
 
#### Pruebas y documentación
 
- Pruebas de sus funcionalidades.
- Documentar sus funcionalidades.
 
---
 
## Trabajo conjunto
 
- Eliminar los datos de ejemplo de la base de datos.
- Revisión cruzada: cada persona prueba las funcionalidades de otra.
- Revisión conjunta de la aplicación completa.
- Preparación de la demo y de la entrega final.
 
---
 
# Cronograma
 
## Semana 1
 
### Días 1-2
 
- Diseño técnico.
- Campo idioma en la entidad Obra.
- Servicio común de actividad.
- Diseño de puntos, insignias, logros y sanciones.
- Diseño de las categorías de notificaciones.
 
### Días 3-5
 
- Implementación backend.
- Pruebas unitarias.
- Persistencia.
 
---
 
## Semana 2
 
### Días 6-7
 
- Frontend.
- Integración.
- Validaciones.
 
### Día 8
 
- Revisión cruzada.
- Corrección de errores.
 
### Día 9
 
- Eliminar datos de ejemplo.
- Revisión conjunta de la aplicación.
- Congelar el código (solo se corrigen errores).
 
### Día 10
 
- Documentación final.
- Revisión de criterios de aceptación.
- Demo interna y entrega.
 
---
 
# Definición de Listo (Definition of Ready)
 
Una historia entra en un sprint solo si cumple estas condiciones:
 
- Tiene criterios de aceptación medibles.
- Tiene un tamaño asignado en la escala de [Estimación y métricas](Estimaci%C3%B3n-y-m%C3%A9tricas).
- Tiene su dependencia de otras historias anotada.
- Cabe en la capacidad del sprint o, si es grande, está dividida en partes que se pueden cerrar por separado.
- El Product Owner la ha colocado en el orden del Backlog.
 
---
 
# Capacidad, dependencias y contingencia
 
- **Capacidad según datos reales** (en número de historias, hasta tener la escala en horas de [Estimación y métricas](Estimaci%C3%B3n-y-m%C3%A9tricas)): en el Sprint 3 se cerraron 7 historias y en el Sprint 4, 14. El Sprint 5 incluye 17 historias, pero varias ya estaban avanzadas o con trabajo parcial (H1.3, H4.2, H4.5, H6.1, H8.1) y las tareas de corrección de los sprints anteriores están incluidas en ellas.
- **Objetivo medible:** cerrar las historias pendientes en el orden del Backlog y dejar la aplicación estable. Si a mitad de sprint no se han cerrado al menos 9 de las 17, se recortan las de menor prioridad (H9.1, H9.2 y H9.3, en ese orden inverso).
- **Dependencias:** H8.2 y H8.3 dependen de H8.1; H5.2 depende de H5.1; H9.2 y H9.3 dependen de H9.1.
- **Contingencia:** si una historia no cabe, se divide en una parte mínima y otra ampliable. Responsable de vigilarlo: Álvaro Mota. Revisión: daily de mitad de sprint.
 
---
 
# Definición de Hecho
 
Una historia se considerará terminada cuando:
 
- El código esté subido al repositorio.
- Cumpla todos los criterios de aceptación.
- Haya sido revisada por otro miembro del equipo.
- Funcione correctamente con la base de datos compartida.
- No tenga errores críticos.
- Esté integrada en la rama principal.
 
---
 
# Resultado esperado
 
Al finalizar el Sprint 5 deberán quedar terminadas:
 
- H1.3
- H2.1
- H2.5
- H2.7
- H4.2
- H4.5
- H5.1
- H5.2
- H6.1
- H8.1
- H8.2
- H8.3
- H9.1
- H9.2
- H9.3
- Mejoras de búsqueda.
- Mejora visual (espacios y modo oscuro).
 
# Sprint 4 - Planificación
 
## Objetivo del Sprint
 
Completar las funcionalidades más importantes pendientes relacionadas con estadísticas, perfiles, actividad de usuario, progreso, moderación y funcionalidades sociales, dejando la plataforma prácticamente terminada para el último sprint.
 
 
---
 
## H1.8 - Registrar progreso
 
### Pendiente
 
- Libros: páginas leídas.
- Series: temporada actual.
- Series: capítulo actual.
- Mostrar progreso en perfil.
 
---
 
## H1.10 - Estadísticas de actividad
 
- Películas vistas.
- Libros leídos.
- Géneros favoritos.
- Filtro temporal.
 
---
 
## H1.11 - Exportar datos
 
- Exportar listas.
- Exportar valoraciones.
- Exportar reseñas.
- Descarga de archivo.
 
---
 
## H4.5 - Historial de actividad
 
- Mostrar actividad reciente.
- Cambios de estado.
- Valoraciones.
- Reseñas.
- Actividades ordenadas cronológicamente.
 
---
 
## H4.6 - Nombre de usuario
 
- Username único.
- Cambio de username.
- Validaciones.
- Actualización global en la aplicación.
 
---
 
## H5.3 - Privacidad del perfil
 
- Público.
- Privado.
- Solo amigos.
- Persistencia entre sesiones.
 
---
 
## H6.3 - Recuperar contraseña
 
- Solicitud de recuperación.
- Generación de token.
- Nueva contraseña.
- Caducidad del enlace.
 
---
 
## H7.1 - Seguir usuarios
 
- Seguir.
- Dejar de seguir.
- Ver seguidores.
- Ver seguidos.
 
---
 
## H7.3 - Comentarios en reseñas
 
- Crear comentarios.
- Editarlos.
- Eliminarlos.
- Notificar al autor.
 
---
 
## H7.4 - Me gusta en reseñas
 
- Dar me gusta.
- Quitar me gusta.
- Actualización de contador.
- Notificación al autor.
 
---
 
## H8.1 - Moderación de obras
 
### Pendiente
 
- Justificación de aprobación/rechazo.
- Notificación al autor.
 
---
 
## Mejora visual
 
- Colores para etiquetas:
  - Libros.
  - Películas.
  - Series.
  - Videojuegos.
  - Música.
 
---
 
# Reparto del Trabajo
 
## Persona 1 - Estadísticas, exportación y progreso
 
### Historias asignadas
 
- H1.8 Registrar progreso.
- H1.10 Estadísticas.
- H1.11 Exportar datos.
 
### Tareas
 
#### Progreso
 
- Páginas leídas en libros.
- Temporada actual en series.
- Capítulo actual en series.
- Mostrar progreso en perfil.
 
#### Estadísticas
 
- Número de películas vistas.
- Número de libros leídos.
- Géneros favoritos.
- Filtros temporales.
 
#### Exportación
 
- Exportar listas.
- Exportar valoraciones.
- Exportar reseñas.
- Descarga de archivo.
 
---
 
## Persona 2 - Perfiles y actividad
 
### Historias asignadas
 
- H4.5 Historial de actividad.
- H5.3 Privacidad del perfil.
- H6.3 Recuperar contraseña.
 
### Tareas
- Conectar la API
 
#### Estados
 
- Mostrar estado en perfil.
- Mostrar estado en listas.
- Adaptar textos según tipo.
 
#### Actividad
 
- Registro de acciones.
- Historial cronológico.
- Visualización en perfil.
 
#### Privacidad
 
- Público.
- Privado.
- Solo amigos.
 
#### Recuperación
 
- Solicitud de recuperación.
- Restablecimiento de contraseña.
 
---
 
## Persona 3 - Descubrimiento y catálogo
 
### Historias asignadas
 
- H2.4 Obras similares.
- H3.3 Creadores relacionados.
 
### Tareas
- Meter los géneros en la ficha técnica de la obra.
#### Obras similares
 
- Recomendaciones por género.
- Recomendaciones por creador.
- Mostrar mínimo cinco.
 
#### Creadores relacionados
 
- Colaboradores frecuentes.
- Proyectos compartidos.
- Enlaces directos.
 
#### Mejora catálogo
 
- Añadir géneros a todas las obras.
- Revisar fichas técnicas.
- Mejorar la información mostrada.
 
---
 
## Persona 4 - Funcionalidades sociales
 
### Historias asignadas
 
- H4.6 Nombre de usuario.
- H7.1 Seguir usuarios.
- H7.3 Comentarios en reseñas.
- H7.4 Me gusta en reseñas.
 
### Tareas
 
#### Perfil
 
- Username único.
- Cambio de username.
- Validación de disponibilidad.
 
#### Social
 
- Sistema de seguidores.
- Sistema de comentarios.
- Sistema de likes.
- Actualización de contadores.
 
---
 
## Persona 5 - Moderación y experiencia visual
 
### Historias asignadas
 
- H1.3 Editar obra enviada.
- H8.1 Moderación de obras.
 
### Tareas
 
#### Obras
 
- Edición de obras.
- Revalidación automática.
 
#### Moderación
 
- Justificaciones.
- Notificaciones.
- Mejoras del panel de moderación.
 
#### Diseño
 
- Colorear etiquetas por tipo:
  - Libro.
  - Película.
  - Serie.
  - Videojuego.
  - Música.
 
- Mejoras visuales generales.
- Revisión de consistencia de interfaz.
 
---
 
# Cronograma
 
## Semana 1
 
### Días 1-2
 
- Diseño técnico.
- Modelo de datos.
- Entidades nuevas.
- Endpoints necesarios.
 
### Días 3-5
 
- Implementación backend.
- Pruebas unitarias.
- Persistencia.
 
---
 
## Semana 2
 
### Días 6-8
 
- Frontend.
- Integración.
- Validaciones.
 
### Días 9-10
 
- Testing completo.
- Corrección de errores.
- Revisión de criterios de aceptación.
- Demo interna.
 
---
 
# Resultado esperado
 
Al finalizar el Sprint 4 deberán quedar terminadas:
 
- H1.1
- H1.8
- H1.10
- H1.11
- H4.5
- H4.6
- H5.3
- H6.3
- H7.1
- H7.3
- H7.4
- H8.1
 
Y quedar muy avanzadas:
 
- H2.4
- H3.3
 
# Sprint 3 - Planificación
 
## Objetivo del Sprint
 
Desarrollar una versión más completa de la plataforma que permita a un usuario:
 
- Consultar perfiles y listas públicas de otros usuarios.
- Compartir listas mediante enlaces.
- Subir nuevas obras como autor.
- Registrar y consultar su progreso en una obra.
- Consultar estadísticas y hábitos de consumo.
- Acceder a fichas técnicas más completas.
- Navegar entre creadores y sus obras relacionadas.
- Personalizar mejor su perfil mediante foto y banner.
- Consultar su actividad reciente.
- Disfrutar de una experiencia de uso más rápida, intuitiva y visualmente más cuidada.
 
---
 
# Historias de Usuario Incluidas
 
## H2.6 - Listas públicas de otros usuarios
 
**Como usuario, quiero consultar las listas públicas de otros usuarios para encontrar nuevas recomendaciones.**
 
### Criterios de aceptación
 
- Puedo acceder a listas públicas.
- Puedo abrir las fichas de las obras que contienen.
- Puedo ver quién creó la lista.
- Las listas muestran una descripción.
 
---
 
## H7.5 - Compartir listas
 
**Como usuario, quiero compartir una lista pública mediante un enlace para recomendar contenido a otras personas.**
 
### Criterios de aceptación
 
- Cada lista pública dispone de una URL única.
- Puedo copiar la URL.
- Los usuarios autorizados pueden acceder.
- La lista mantiene su configuración de privacidad.
 
---
 
## H1.3 - Subir obra
 
**Como autor, quiero poder subir mi obra a la plataforma para que los usuarios puedan descubrirla.**
 
### Criterios de aceptación
 
- Puedo crear una ficha nueva.
- La ficha queda pendiente de validación.
- Puedo editar la información enviada.
- Puedo consultar el estado de validación.
 
---
 
## H1.8 - Registrar progreso
 
**Como usuario, quiero registrar mi progreso en una obra para saber cuánto me falta para completarla.**
 
### Criterios de aceptación
 
- En libros puedo registrar páginas leídas.
- En series puedo registrar episodios vistos.
- En videojuegos puedo registrar porcentaje completado.
- El progreso se muestra en mi perfil.
 
---
 
# Sprint 4 - Planificación
 
## Objetivo del Sprint
 
Completar las funcionalidades más importantes pendientes relacionadas con estadísticas, perfiles, actividad de usuario, progreso, moderación y funcionalidades sociales, dejando la plataforma prácticamente terminada para el último sprint.
 
 
---
 
## H1.8 - Registrar progreso
 
### Pendiente
 
- Libros: páginas leídas.
- Series: temporada actual.
- Series: capítulo actual.
- Mostrar progreso en perfil.
 
---
 
## H1.10 - Estadísticas de actividad
 
- Películas vistas.
- Libros leídos.
- Géneros favoritos.
- Filtro temporal.
 
---
 
## H1.11 - Exportar datos
 
- Exportar listas.
- Exportar valoraciones.
- Exportar reseñas.
- Descarga de archivo.
 
---
 
## H4.5 - Historial de actividad
 
- Mostrar actividad reciente.
- Cambios de estado.
- Valoraciones.
- Reseñas.
- Actividades ordenadas cronológicamente.
 
---
 
## H4.6 - Nombre de usuario
 
- Username único.
- Cambio de username.
- Validaciones.
- Actualización global en la aplicación.
 
---
 
## H5.3 - Privacidad del perfil
 
- Público.
- Privado.
- Solo amigos.
- Persistencia entre sesiones.
 
---
 
## H6.3 - Recuperar contraseña
 
- Solicitud de recuperación.
- Generación de token.
- Nueva contraseña.
- Caducidad del enlace.
 
---
 
## H7.1 - Seguir usuarios
 
- Seguir.
- Dejar de seguir.
- Ver seguidores.
- Ver seguidos.
 
---
 
## H7.3 - Comentarios en reseñas
 
- Crear comentarios.
- Editarlos.
- Eliminarlos.
- Notificar al autor.
 
---
 
## H7.4 - Me gusta en reseñas
 
- Dar me gusta.
- Quitar me gusta.
- Actualización de contador.
- Notificación al autor.
 
---
 
## H8.1 - Moderación de obras
 
### Pendiente
 
- Justificación de aprobación/rechazo.
- Notificación al autor.
 
---
 
## Mejora visual
 
- Colores para etiquetas:
  - Libros.
  - Películas.
  - Series.
  - Videojuegos.
  - Música.
 
---
 
# Reparto del Trabajo
 
## Persona 1 - Estadísticas, exportación y progreso
 
### Historias asignadas
 
- H1.8 Registrar progreso.
- H1.10 Estadísticas.
- H1.11 Exportar datos.
 
### Tareas
 
#### Progreso
 
- Páginas leídas en libros.
- Temporada actual en series.
- Capítulo actual en series.
- Mostrar progreso en perfil.
 
#### Estadísticas
 
- Número de películas vistas.
- Número de libros leídos.
- Géneros favoritos.
- Filtros temporales.
 
#### Exportación
 
- Exportar listas.
- Exportar valoraciones.
- Exportar reseñas.
- Descarga de archivo.
 
---
 
## Persona 2 - Perfiles y actividad
 
### Historias asignadas
 
- H4.5 Historial de actividad.
- H5.3 Privacidad del perfil.
- H6.3 Recuperar contraseña.
 
### Tareas
- Conectar la API
 
#### Estados
 
- Mostrar estado en perfil.
- Mostrar estado en listas.
- Adaptar textos según tipo.
 
#### Actividad
 
- Registro de acciones.
- Historial cronológico.
- Visualización en perfil.
 
#### Privacidad
 
- Público.
- Privado.
- Solo amigos.
 
#### Recuperación
 
- Solicitud de recuperación.
- Restablecimiento de contraseña.
 
---
 
## Persona 3 - Descubrimiento y catálogo
 
### Historias asignadas
 
- H2.4 Obras similares.
- H3.3 Creadores relacionados.
 
### Tareas
- Meter los géneros en la ficha técnica de la obra.
#### Obras similares
 
- Recomendaciones por género.
- Recomendaciones por creador.
- Mostrar mínimo cinco.
 
#### Creadores relacionados
 
- Colaboradores frecuentes.
- Proyectos compartidos.
- Enlaces directos.
 
#### Mejora catálogo
 
- Añadir géneros a todas las obras.
- Revisar fichas técnicas.
- Mejorar la información mostrada.
 
---
 
## Persona 4 - Funcionalidades sociales
 
### Historias asignadas
 
- H4.6 Nombre de usuario.
- H7.1 Seguir usuarios.
- H7.3 Comentarios en reseñas.
- H7.4 Me gusta en reseñas.
 
### Tareas
 
#### Perfil
 
- Username único.
- Cambio de username.
- Validación de disponibilidad.
 
#### Social
 
- Sistema de seguidores.
- Sistema de comentarios.
- Sistema de likes.
- Actualización de contadores.
 
---
 
## Persona 5 - Moderación y experiencia visual
 
### Historias asignadas
 
- H1.3 Editar obra enviada.
- H8.1 Moderación de obras.
 
### Tareas
 
#### Obras
 
- Edición de obras.
- Revalidación automática.
 
#### Moderación
 
- Justificaciones.
- Notificaciones.
- Mejoras del panel de moderación.
 
#### Diseño
 
- Colorear etiquetas por tipo:
  - Libro.
  - Película.
  - Serie.
  - Videojuego.
  - Música.
 
- Mejoras visuales generales.
- Revisión de consistencia de interfaz.
 
---
 
# Cronograma
 
## Semana 1
 
### Días 1-2
 
- Diseño técnico.
- Modelo de datos.
- Entidades nuevas.
- Endpoints necesarios.
 
### Días 3-5
 
- Implementación backend.
- Pruebas unitarias.
- Persistencia.
 
---
 
## Semana 2
 
### Días 6-8
 
- Frontend.
- Integración.
- Validaciones.
 
### Días 9-10
 
- Testing completo.
- Corrección de errores.
- Revisión de criterios de aceptación.
- Demo interna.
 
---
 
# Resultado esperado
 
Al finalizar el Sprint 4 deberán quedar terminadas:
 
- H1.1
- H1.8
- H1.10
- H1.11
- H4.5
- H4.6
- H5.3
- H6.3
- H7.1
- H7.3
- H7.4
- H8.1
 
Y quedar muy avanzadas:
 
- H2.4
- H3.3
 
# Sprint 3 - Planificación
 
## Objetivo del Sprint
 
Desarrollar una versión más completa de la plataforma que permita a un usuario:
 
- Consultar perfiles y listas públicas de otros usuarios.
- Compartir listas mediante enlaces.
- Subir nuevas obras como autor.
- Registrar y consultar su progreso en una obra.
- Consultar estadísticas y hábitos de consumo.
- Acceder a fichas técnicas más completas.
- Navegar entre creadores y sus obras relacionadas.
- Personalizar mejor su perfil mediante foto y banner.
- Consultar su actividad reciente.
- Disfrutar de una experiencia de uso más rápida, intuitiva y visualmente más cuidada.
 
---
 
# Historias de Usuario Incluidas
 
## H2.6 - Listas públicas de otros usuarios
 
**Como usuario, quiero consultar las listas públicas de otros usuarios para encontrar nuevas recomendaciones.**
 
### Criterios de aceptación
 
- Puedo acceder a listas públicas.
- Puedo abrir las fichas de las obras que contienen.
- Puedo ver quién creó la lista.
- Las listas muestran una descripción.
 
---
 
## H7.5 - Compartir listas
 
**Como usuario, quiero compartir una lista pública mediante un enlace para recomendar contenido a otras personas.**
 
### Criterios de aceptación
 
- Cada lista pública dispone de una URL única.
- Puedo copiar la URL.
- Los usuarios autorizados pueden acceder.
- La lista mantiene su configuración de privacidad.
 
---
 
## H1.3 - Subir obra
 
**Como autor, quiero poder subir mi obra a la plataforma para que los usuarios puedan descubrirla.**
 
### Criterios de aceptación
 
- Puedo crear una ficha nueva.
- La ficha queda pendiente de validación.
- Puedo editar la información enviada.
- Puedo consultar el estado de validación.
 
---
 
## H1.8 - Registrar progreso
 
**Como usuario, quiero registrar mi progreso en una obra para saber cuánto me falta para completarla.**
 
### Criterios de aceptación
 
- En libros puedo registrar páginas leídas.
- En series puedo registrar episodios vistos.
- En videojuegos puedo registrar porcentaje completado.
- El progreso se muestra en mi perfil.
 
---
 
## H1.10 - Estadísticas de actividad
 
**Como usuario, quiero consultar estadísticas de mi actividad para conocer mis hábitos de consumo cultural.**
 
### Criterios de aceptación
 
- Puedo ver el número de películas vistas.
- Puedo ver el número de libros leídos.
- Puedo consultar mis géneros favoritos.
- Puedo filtrar estadísticas por periodo temporal.
 
---
 
## H3.1 - Ficha de creador
 
**Como usuario, quiero acceder a la ficha de un creador desde una obra para conocer más información sobre él.**
 
### Criterios de aceptación
 
- El nombre del creador es un enlace.
- La ficha incluye una fotografía.
- La ficha incluye una biografía.
- La ficha muestra sus obras relacionadas.
 
---
 
## H3.2 - Filmografía/Bibliografía
 
**Como usuario, quiero consultar la trayectoria completa de un creador para explorar toda su obra.**
 
### Criterios de aceptación
 
- Las obras están ordenadas por año.
- Se muestran las tres obras más relevantes.
- Existen enlaces a las fichas de cada obra.
- La información está agrupada por tipo de contenido.
 
---
 
## H4.2 - Foto de perfil
 
**Como usuario, quiero personalizar mi foto de perfil para identificar visualmente mi cuenta.**
 
### Criterios de aceptación
 
- Puedo subir una imagen.
- Puedo cambiarla posteriormente.
- La imagen aparece en mi perfil.
- La imagen aparece junto a mis publicaciones.
 
---
 
## H4.4 - Banner de perfil
 
**Como usuario, quiero establecer una imagen de banner para personalizar la cabecera de mi perfil.**
 
### Criterios de aceptación
 
- Puedo subir una imagen de banner.
- Puedo cambiarla cuando quiera.
- Se muestra en la parte superior del perfil.
- Cumple las restricciones de tamaño definidas.
 
---
 
## H4.5 - Actividad reciente
 
**Como usuario, quiero ver un resumen de mi actividad reciente para consultar rápidamente mis últimas acciones.**
 
### Criterios de aceptación
 
- Se muestran las últimas valoraciones.
- Se muestran las últimas reseñas.
- Se muestran las últimas obras completadas.
- La información está ordenada cronológicamente.
 
---
 
## Mejoras técnicas y de usabilidad
 
### Funcionalidades incluidas
 
- Buscar pulsando Intro.
- Mostrar obras antes de realizar una búsqueda.
- Mostrar géneros en las fichas técnicas.
- Representar valoraciones mediante estrellas visuales.
- Acceso rápido al perfil mediante avatar en la cabecera.
- Creación de un logotipo para la plataforma.
- Mejoras visuales generales.
- Optimización de rendimiento y tiempos de carga.
- Importación automática de obras para ampliar el catálogo y enriquecer las fichas técnicas.
 
---
 
# Reparto del Trabajo
 
## Persona 1 - Creadores y fichas técnicas
 
### Historias asignadas
 
- H3.1 Ficha de creador.
- H3.2 Filmografía/Bibliografía.
 
### Tareas
 
#### Base de datos
 
- Crear entidad Creador.
- Relacionar creadores con obras.
- Almacenar fotografía y biografía.
 
#### Backend
 
- Endpoint de ficha de creador.
- Endpoint de obras asociadas.
- Endpoint de creadores relacionados.
 
#### Frontend
 
- Página de creador.
- Enlace desde ficha técnica.
- Visualización de obras relacionadas.
 
### Dependencias
 
Necesita que las obras tengan creadores asociados.
 
---
 
## Persona 2 - Perfiles y actividad
 
### Historias asignadas
 
- H4.2 Foto de perfil.
- H4.4 Banner.
- H4.5 Actividad reciente.
 
### Tareas
 
#### Base de datos
 
- Almacenamiento de imágenes.
- Almacenamiento de actividad reciente.
 
#### Backend
 
- Endpoint de subida de imagen.
- Endpoint de banner.
- Endpoint de actividad reciente.
 
#### Frontend
 
- Gestión de foto de perfil.
- Gestión de banner.
- Panel de actividad reciente.
 
### Dependencias
 
Necesita usuarios autenticados.
 
---
 
## Persona 3 - Progreso y estadísticas
 
### Historias asignadas
 
- H1.8 Registrar progreso.
- H1.10 Estadísticas.
 
### Tareas
 
#### Base de datos
 
- Tabla de progreso.
- Relación usuario-obra-progreso.
 
#### Backend
 
- Endpoint de progreso.
- Endpoint de estadísticas.
 
#### Frontend
 
- Formulario de progreso.
- Panel de estadísticas.
- Visualización de hábitos de consumo.
 
### Dependencias
 
Necesita estados y perfiles implementados.
 
---
 
## Persona 4 - Contenido social y autores
 
### Historias asignadas
 
- H2.6 Listas públicas.
- H7.5 Compartir listas.
- H1.3 Subir obra.
 
### Tareas
 
#### Base de datos
 
- Relaciones de listas públicas.
- Estado de validación de obras.
- Relación autor-obra.
 
#### Backend
 
- Endpoint de listas públicas.
- Endpoint de compartir lista.
- Endpoint de creación de obra.
- Endpoint de edición de obra.
- Endpoint de consulta de validación.
 
#### Frontend
 
- Página de listas públicas.
- Botón de compartir lista.
- Formulario de subida de obra.
- Vista de estado de validación.
 
### Dependencias
 
Necesita autenticación de usuarios.
 
---
 
## Persona 5 - UX, diseño y rendimiento
 
### Historias asignadas
 
- Mejoras técnicas y de usabilidad.
 
### Tareas
 
#### Frontend
 
- Búsqueda al pulsar Intro.
- Mostrar obras antes de buscar.
- Mostrar géneros en ficha técnica.
- Sustituir valoraciones numéricas por estrellas.
- Crear logotipo.
- Añadir avatar de acceso rápido al perfil.
- Mejorar navegación y diseño general.
 
#### Optimización
 
- Reducir consultas innecesarias.
- Optimizar carga de datos.
- Mejorar tiempos de respuesta.
- Revisar rendimiento frontend/backend.
 
#### Testing
 
- Pruebas de rendimiento.
- Pruebas de interfaz.
- Compatibilidad móvil.
 
### Dependencias
 
Necesita integración de las funcionalidades principales.
 
---
 
## Trabajo conjunto
 
### Ampliación automática del catálogo
 
Todos los integrantes colaborarán en:
 
- Investigar APIs externas.
- Importar nuevas obras automáticamente.
- Completar información de géneros.
- Completar información de creadores.
- Mejorar las fichas técnicas.
- Obtener imágenes y metadatos automáticamente.
- Ampliar el catálogo de la plataforma.
 
---
 
# Cronograma sugerido
 
## Semana 1
 
### Días 1-2
 
- Diseño de entidad Creador.
- Diseño del sistema de progreso.
- Diseño de estadísticas.
- Diseño del sistema de subida de obras.
- Diseño de almacenamiento de imágenes.
 
### Días 3-5
 
- Desarrollo de fichas de creadores.
- Desarrollo de progreso.
- Desarrollo de estadísticas.
- Desarrollo de foto de perfil y banner.
- Desarrollo de listas públicas.
 
# Sprint 2 - Planificación
 
## Objetivo del Sprint
 
Desarrollar una versión más completa de la plataforma que permita a un usuario:
 
- Registrarse e iniciar sesión.
- Disponer de un perfil personalizado.
- Guardar obras favoritas.
- Crear listas personalizadas de obras.
- Gestionar estados de consumo desde la propia página web.
- Asociar valoraciones y reseñas a su perfil.
- Buscar obras empleando filtros y autocompletado.
- Disfrutar de una interfaz visual más atractiva.
- Trabajar sobre una base de datos compartida por todo el equipo.
 
---
 
# Historias de Usuario Incluidas
 
## H6.1 - Registro
 
**Como usuario, quiero registrarme mediante correo electrónico para disponer de una cuenta personal.**
 
### Criterios de aceptación
 
- Debo proporcionar un correo válido.
- Recibo un correo de verificación.
- No puedo registrar correos duplicados.
- La cuenta queda activa tras la validación.
 
---
 
## H6.2 - Inicio de sesión
 
**Como usuario, quiero iniciar sesión para acceder a mis datos personales.**
 
### Criterios de aceptación
 
- El usuario puede registrarse con nombre, correo y contraseña.
- El usuario puede iniciar sesión con sus credenciales.
- Se muestra un mensaje en caso de error.
- La sesión se mantiene durante la navegación.
 
---
 
## H3.2 - Perfil de usuario
 
**Como usuario, quiero escribir una biografía para presentarme ante otros usuarios.**
 
### Criterios de aceptación
 
- Puedo escribir una descripción personal.
- Puedo editarla.
- Se muestra en el perfil.
- Existe un límite de caracteres.
 
---
 
## H4.1 - Favoritos
 
**Como usuario, quiero fijar mis obras favoritas en mi perfil para mostrar mis preferencias principales.**
 
### Criterios de aceptación
 
- Puedo fijar hasta cinco obras por categoría.
- Las obras aparecen destacadas.
- Puedo cambiar el orden.
- Puedo sustituirlas por otras.
 
 
---
 
## H1.6 - Crear listas personalizadas
 
**Como usuario, quiero crear listas personalizadas para organizar mis obras.**
 
### Criterios de aceptación
 
- Puedo asignar un nombre a la lista.
- Puedo seleccionar si es pública o privada.
- Puedo acceder a ella desde mi perfil.
- Puedo modificar sus datos posteriormente.
 
---
 
## H1.7 - Modificar listas personalizadas
 
**Como usuario, quiero añadir obras a mis listas para organizarlas según mis propios criterios.**
 
### Criterios de aceptación
 
- Puedo añadir una obra a varias listas.
- Puedo eliminar una obra de una lista.
- Puedo consultar cuántas obras contiene una lista.
- Los cambios se guardan automáticamente.
 
---
 
## H1.1 - Gestión estados
 
**Como usuario, quiero marcar una obra con un estado básico (quiero ver o leer / visto o leído) para organizar el contenido.**
 
### Criterios de aceptación
 
- Puedo cambiar el estado del contenido en cualquier momento.
- El estado del contenido se refleja en mi perfil y en mis listas.
- El estado es diferente según el tipo de obra (libro, película, serie, videojuego o música).
 
---
 
## H1.9 - Abandonar una obra
 
**Como usuario, quiero marcar una obra como abandonada para reflejar que no deseo continuarla.**
 
### Criterios de aceptación
 
- Puedo establecer el estado "Abandonado".
- El estado se muestra en mi perfil.
- Puedo cambiar posteriormente a otro estado.
- La obra permanece registrada en mi historial.
 
 
---
 
## H1.12 - Valoraciones y reseñas individuales
 
**Como usuario, quiero que mis valoraciones y reseñas estén asociadas únicamente a mi perfil.**
 
### Criterios de aceptación
 
- Cada valoración pertenece a un usuario concreto.
- Cada reseña pertenece a un usuario concreto.
- Puedo modificar mis valoraciones.
- Puedo modificar mis reseñas.
- Mi actividad aparece en mi perfil.
 
---
 
## H2.3 - Filtros de búsqueda
 
**Como usuario, quiero filtrar los resultados de búsqueda para encontrar obras más fácilmente.**
 
### Criterios de aceptación
 
- Existen filtros para libros.
- Existen filtros para películas.
- Existen filtros para series.
- Existen filtros para videojuegos y música.
 
---
 
## H2.4 - Autocompletado
 
**Como usuario, quiero recibir sugerencias mientras escribo para encontrar obras de forma más rápida.**
 
### Criterios de aceptación
 
- El buscador muestra sugerencias en tiempo real.
- Las sugerencias coinciden con títulos existentes.
- Puedo acceder directamente a una obra desde una sugerencia.
 
---
 
## H11.1 - Mejora visual de la plataforma
 
**Como usuario, quiero una interfaz visual más agradable para mejorar la experiencia de uso.**
 
### Criterios de aceptación
 
- El diseño es consistente en todas las páginas.
- Los resultados de búsqueda tienen un formato uniforme.
- La ficha técnica presenta correctamente toda la información.
- La aplicación es usable desde dispositivos móviles.
 
---
 
## H2.9 - Ampliación del catálogo
 
**Como usuario, quiero disponer de más contenido para explorar la plataforma.**
 
### Criterios de aceptación
 
- La base de datos contiene un número significativo de obras.
- Las obras incluyen información básica completa.
- Las obras pueden aparecer en el buscador y en las fichas técnicas.
 
---
 
# Reparto del Trabajo
 
## Persona 1 - Usuarios y Autenticación
 
### Historia asignada
 
H6.1 y H.2 - Registro e inicio de sesión
 
### Tareas
 
#### Base de datos
 
- Crear tabla Usuario.
- Configurar almacenamiento seguro de contraseñas.
 
#### Backend
 
- Endpoint de registro.
- Endpoint de inicio de sesión.
- Gestión de autenticación.
 
#### Frontend
 
- Página de registro.
- Página de inicio de sesión.
 
### Dependencias
 
Ninguna.
 
---
 
## Persona 2 - Perfil, Favoritos y Listas
 
### Historias asignadas
 
- H3.2 Perfil de usuario
- H4.1 Favoritos
- H1.6 y H1.7 Listas personalizadas
 
### Tareas
 
#### Base de datos
 
- Tabla de favoritos.
- Tabla de listas.
- Relaciones usuario-obra.
 
#### Backend
 
- Endpoints de favoritos.
- Endpoints de listas.
- Endpoint de perfil.
 
#### Frontend
 
- Página de perfil.
- Gestión de favoritos.
- Gestión de listas.
 
### Dependencias
 
Necesita usuarios creados por Persona 1.
 
---
 
## Persona 3 - Estados, Valoraciones y Reseñas
 
### Historias asignadas
 
- H1.1 Gestión de estados
- H1.9 Abandonar una obra
- H1.12 Valoraciones y reseñas individuales
 
### Tareas
 
#### Base de datos
 
- Adaptar estados para que dependan del usuario.
- Relacionar valoraciones con usuarios.
- Relacionar reseñas con usuarios.
 
#### Backend
 
- Actualizar endpoints de estados.
- Actualizar endpoints de valoraciones.
- Actualizar endpoints de reseñas.
 
#### Frontend
 
- Selector de estados en ficha técnica.
- Mostrar valoración del usuario.
- Mostrar reseña del usuario.
 
### Dependencias
 
Necesita autenticación implementada.
 
---
 
## Persona 4 - Buscador Avanzado
 
### Historias asignadas
 
- H2.3 Filtros de búsqueda
- H2.4 Autocompletado
 
### Tareas
 
#### Backend
 
- Endpoint de autocompletado.
- Endpoint de filtrado.
 
#### Frontend
 
- Filtros por tipo.
- Sugerencias dinámicas.
- Integración con búsqueda existente.
 
#### Testing
 
- Pruebas de autocompletado.
- Pruebas de filtros combinados.
 
### Dependencias
 
Necesita obras disponibles en la base de datos.
 
---
 
## Persona 5 - Diseño y Experiencia de Usuario
 
### Historia asignada
 
- H11.1 Mejora visual de la plataforma
 
### Tareas
 
#### Diseño
 
- Rediseño de cabecera y navegación.
- Mejora de estilos globales.
- Mejora de páginas de resultados.
- Mejora de ficha técnica.
- Unificar la visualización de ficha técnica, valoraciones y reseñas.
 
#### Frontend
 
- Aplicar estilos responsivos.
- Unificar componentes visuales.
 
#### Testing
 
- Pruebas en diferentes resoluciones.
 
### Dependencias
 
Necesita las páginas principales desarrolladas por el resto del equipo.
 
---
Conjuntamente, haremos la historia H2.9, ampliando todos la base de datos conjunta.
---
 
# Cronograma sugerido
 
## Semana 1
 
### Días 1-2
 
- Configuración de la base de datos compartida.
- Diseño del sistema de usuarios.
- Creación de entidades y relaciones.
 
### Días 3-5
 
- Desarrollo de registro e inicio de sesión.
- Desarrollo del perfil.
- Implementación de listas y favoritos.
- Desarrollo de filtros y autocompletado.
 
---
 
## Semana 2
 
### Días 6-8
 
- Integración de usuarios con estados, valoraciones y reseñas.
- Mejoras visuales.
- Carga de nuevas obras.
 
### Días 9-10
 
- Testing completo.
- Corrección de errores.
- Documentación.
- Preparación de la presentación.
 
---
 
# Definición de Hecho
 
Una historia se considerará terminada cuando:
 
- El código esté subido al repositorio.
- Cumpla todos los criterios de aceptación.
- Haya sido revisada por otro miembro del equipo.
- Funcione correctamente con la base de datos compartida.
- No tenga errores críticos.
- Esté integrada en la rama principal.
 
---
 
# Resultado esperado al finalizar el Sprint
 
El usuario podrá:
 
✅ Registrarse e iniciar sesión.✅ Disponer de un perfil personalizado.✅ Añadir obras favoritas.✅ Crear listas personalizadas.✅ Gestionar estados directamente desde la web.✅ Guardar valoraciones y reseñas asociadas a su perfil.✅ Buscar obras utilizando filtros.✅ Utilizar autocompletado en el buscador.✅ Acceder a una interfaz más cuidada y moderna.✅ Consultar un catálogo más amplio de obras.✅ Utilizar una base de datos compartida entre todo el equipo.
 
Este Sprint constituye un producto mínimo viable.
 
 
# Sprint 1 - Planificación
## Objetivo del Sprint
Desarrollar una primera versión funcional de la plataforma que permita a un usuario:
- Buscar una obra.
- Consultar la ficha técnica de una obra.
- Marcar una obra según su estado de consumo.
- Valorar una obra mediante estrellas.
- _Escribir una reseña_. (En caso de que de tiempo)
 
# Historias de Usuario Incluidas
 
## H1.2 - Ver ficha técnica de una obra
**Como usuario, quiero ver la ficha técnica detallada de una obra para consultar sus datos formales.**
### Criterios de aceptación
- La ficha incluye los datos relevantes según el tipo de obra.
- La ficha muestra autores, reparto o creadores.
- La ficha muestra mi estado personal sobre la obra.
- La ficha muestra mi valoración si existe.
 
## H2.2 - Buscador unificado
**Como usuario, quiero disponer de un buscador unificado para encontrar obras rápidamente.**
### Criterios de aceptación
- El buscador admite búsquedas por título.
- El buscador muestra resultados relevantes.
- El buscador permite acceder a las fichas técnicas.
- Los resultados aparecen agrupados por tipo.
 
## H1.1 - Gestión de estados
**Como usuario, quiero marcar una obra con un estado básico para organizar el contenido.**
### Estados incluidos en Sprint 1 
- Quiero ver / leer.
- Visto / leído.
 
### Criterios de aceptación
- Puedo cambiar el estado del contenido en cualquier momento.
- El estado se refleja en mi perfil y en mis listas.
- El estado es diferente según el tipo de obra.
 
## H1.4 - Valoraciones
**Como usuario, quiero valorar una obra mediante estrellas para reflejar mi opinión de forma rápida.**
### Criterios de aceptación
- Puedo asignar entre 0 y 5 estrellas.
- Puedo modificar mi valoración.
- La valoración se guarda en mi perfil.
- La valoración aparece en la ficha de la obra.
 
## H1.5 - Reseñas (Objetivo secundario)
**Como usuario, quiero escribir una reseña de una obra para compartir una opinión más detallada.** 
### Criterios de aceptación
- Puedo escribir una reseña de hasta 200 palabras.
- Puedo editar mi reseña.
- Puedo eliminar mi reseña.
- La reseña aparece en mi perfil.
 
# Reparto del Trabajo
# Persona 1 - Gestión de Obras
## Historia asignada: H1.2 - Ficha técnica de obra
 
## Tareas
### Base de datos
- Crear modelo de Obra.
- Crear datos de prueba.
 
### Backend
- Endpoint para obtener información de una obra.
- Endpoint para listar obras.
 
### Frontend
- Página de detalle de obra.
- Mostrar:
    * título
    * imagen
    * descripción
    * autor o creador
    * tipo de obra
 
## Dependencias
Ninguna.
 
# Persona 2 - Buscador
## Historia asignada: H2.2 - Buscador unificado
 
## Tareas
### Backend
- Endpoint de búsqueda.
- Búsqueda por título.
 
### Frontend
- Barra de búsqueda.
- Página de resultados.
- Enlace a ficha de obra.
 
### Testing
- Búsquedas sin resultados.
- Coincidencias parciales.
- Resultados múltiples.
 
## Dependencias
Únicamente necesita acceso a las obras creadas por Persona 1.
 
# Persona 3 - Estados
## Historia asignada: H1.1 - Gestión de estados
## Tareas
### Base de datos
- Tabla de estados de usuario.
 
### Backend
- Crear estado.
- Modificar estado.
- Consultar estado.
 
### Frontend
- Selector de estado.
- Mostrar estado actual.
 
### Testing
- Cambio de estado.
- Persistencia de datos.
 
## Dependencias
Solo requiere el identificador de la obra.
 
# Persona 4 - Valoraciones y Reseñas
 
## Historias asignadas: H1.4 - Valoraciones y H1.5 - Reseñas (si hay tiempo)
 
## Tareas
### Base de datos
- Tabla de valoraciones.
- Tabla de reseñas.
 
### Backend
- Crear valoración.
- Editar valoración.
- Crear reseña.
- Editar reseña.
- Eliminar reseña.
 
### Frontend
- Componente de estrellas.
- Formulario de reseñas.
 
### Testing
- Validar rango 0-5 estrellas.
- Validar límite de 200 palabras.
 
## Dependencias
Solo requiere el identificador de la obra.
 
# Persona 5 - Integración y Calidad
 
## Responsabilidades
 
### Configuración del proyecto
- Repositorio Git.
- Organización de ramas.
- Documentación técnica.
 
### Testing
- Casos de prueba.
- Verificación de criterios de aceptación.
- Detección de errores.
 
### Apoyo al equipo
- Ayudar en bloqueos técnicos.
- Integrar funcionalidades.
- Preparar la demo.
 
## Dependencias
Ninguna.
 
# Cronograma sugerido
## Semana 1
### Días 1-2
- Configuración del proyecto.
- Diseño de base de datos.
- Creación de modelos.
 
### Días 3-5
- Desarrollo individual de funcionalidades.
- Creación de interfaces principales.
 
## Semana 2
### Días 6-8
- Integración frontend-backend.
- Corrección de errores.
 
### Días 9-10
- Testing completo.
- Documentación.
- Preparación de la presentación.
 
# Definición de Hecho 
Una historia se considerará terminada cuando:
 
- El código esté subido al repositorio.
- Cumpla todos los criterios de aceptación.
- Haya sido probada por otro miembro del equipo.
- No tenga errores críticos.
- Esté integrada en la rama principal.
 
# Resultado esperado al finalizar el Sprint
El usuario podrá:
 
✅ Buscar obras.
 
✅ Acceder a la ficha de una obra.
 
✅ Ver información detallada de la obra.
 
✅ Marcar una obra como pendiente o completada.
 
✅ Valorar una obra con estrellas.
 
✅ Escribir una reseña (si se completa la historia opcional).
 
Este Sprint constituye el PMV inicial sobre el que se desarrollarán las funcionalidades más avanzadas en los siguientes sprints.
 
---
 
# Cambios y notas posteriores
 
- Las planificaciones de cada sprint se conservan como **línea base histórica** de lo que se planificó. El estado real de cada historia está en el [Backlog](Backlog) y en las [Sprint Review](Sprint-Review).
- **H1.1 (Estado de obra):** se dio por completada en el Sprint 2 y se planificó de nuevo en el Sprint 4 para adaptar los estados según el tipo de obra. No es una contradicción: es una historia reabierta. Queda anotada como "Hecha en S2 (reabierta en S4)".
- El Sprint 5 usa la versión del Backlog del 10/12/2026.
 