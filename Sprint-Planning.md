# Sprint 4 - Planificación

<br>

## Objetivo del Sprint

<br>

Completar las funcionalidades clave pendientes de la plataforma para llegar a la entrega final con una aplicación sólida, social y bien integrada, permitiendo a los usuarios:

- Completar la gestión de estados y estadísticas personales.
- Descubrir nuevas obras mediante recomendaciones y contenido relacionado.
- Seguir otros usuarios e interactuar con sus reseñas.
- Mantener un historial completo de actividad.
- Exportar sus datos personales.
- Disponer de herramientas básicas de moderación y gestión de comunidad.
- Mejorar la experiencia global de uso y preparación para la defensa del proyecto.

<br>

---

<br>

# Historias de Usuario Incluidas

<br>

## H1.1 - Estados de las obras

<br>

**Como usuario, quiero marcar una obra con un estado básico (quiero ver o leer / visto o leído) para organizar el contenido.**

<br>

### Criterios de aceptación

<br>

- Puedo cambiar el estado del contenido en cualquier momento.
- El estado del contenido se refleja en mi perfil y en mis listas.
- El estado es diferente según el tipo de obra.

<br>

---

<br>

## H1.3 - Editar obra enviada

<br>

**Como autor, quiero poder modificar una obra enviada para corregir o ampliar su información.**

<br>

### Criterios de aceptación

<br>

- Puedo editar la información enviada.
- Los cambios se guardan correctamente.
- La obra vuelve a estado pendiente si ha sido modificada.
- Puedo consultar nuevamente el estado de validación.

<br>

---

<br>

## H1.10 - Estadísticas de actividad

<br>

**Como usuario, quiero consultar estadísticas de mi actividad para conocer mis hábitos de consumo cultural.**

<br>

### Criterios de aceptación

<br>

- Puedo ver el número de películas vistas.
- Puedo ver el número de libros leídos.
- Puedo consultar mis géneros favoritos.
- Puedo filtrar estadísticas por periodo temporal.

<br>

---

<br>

## H1.11 - Exportación de datos

<br>

**Como usuario, quiero exportar mis datos personales para conservar una copia de mi actividad.**

<br>

### Criterios de aceptación

<br>

- Puedo exportar listas.
- Puedo exportar valoraciones.
- Puedo exportar reseñas.
- El archivo se descarga correctamente.

<br>

---

<br>

## H2.4 - Obras similares

<br>

**Como usuario, quiero descubrir obras similares a una que me gusta para ampliar mis opciones de consumo.**

<br>

### Criterios de aceptación

<br>

- La ficha muestra obras relacionadas.
- Las recomendaciones siguen criterios de similitud.
- Puedo acceder a las fichas de las obras sugeridas.
- Se muestran al menos cinco recomendaciones.

<br>

---

<br>

## H3.3 - Creadores relacionados

<br>

**Como usuario, quiero navegar entre creadores relacionados para descubrir colaboraciones y conexiones.**

<br>

### Criterios de aceptación

<br>

- Las fichas muestran colaboradores frecuentes.
- Puedo acceder a sus perfiles mediante enlaces.
- Se indican los proyectos compartidos.
- Los enlaces funcionan correctamente.

<br>

---

<br>

## H4.5 - Historial de actividad

<br>

**Como usuario, quiero consultar mi historial de actividad reciente para recordar las acciones realizadas dentro de la plataforma.**

<br>

### Criterios de aceptación

<br>

- Puedo consultar mi actividad reciente desde mi perfil.
- Se muestran acciones sobre obras, valoraciones y reseñas.
- Las actividades aparecen ordenadas cronológicamente.
- Cada actividad indica la acción y la obra relacionada.
- El historial permanece guardado.

<br>

---

<br>

## H7.1 - Seguir usuarios

<br>

**Como usuario, quiero seguir a otros usuarios para conocer su actividad.**

<br>

### Criterios de aceptación

<br>

- Puedo seguir usuarios.
- Puedo dejar de seguir usuarios.
- Puedo consultar seguidores y seguidos.
- El perfil muestra estas cifras.

<br>

---

<br>

## H7.3 - Comentarios en reseñas

<br>

**Como usuario, quiero comentar las reseñas de otros usuarios para intercambiar opiniones.**

<br>

### Criterios de aceptación

<br>

- Puedo crear comentarios.
- Puedo editarlos.
- Puedo eliminarlos.
- El autor recibe una notificación.

<br>

---

<br>

## H7.4 - Me gusta en reseñas

<br>

**Como usuario, quiero indicar que una reseña me ha gustado para reconocer el contenido útil.**

<br>

### Criterios de aceptación

<br>

- Puedo dar un "me gusta".
- Puedo retirarlo.
- El contador se actualiza.
- El autor recibe una notificación.

<br>

---

<br>

## H8.1 - Moderación de obras

<br>

**Como moderador, quiero revisar las obras enviadas por autores para garantizar la calidad del catálogo.**

<br>

### Criterios de aceptación

<br>

- Puedo aprobar obras.
- Puedo rechazar obras.
- Puedo escribir una justificación.
- El autor recibe una notificación.

<br>

---

<br>

## H8.2 - Reportar contenido

<br>

**Como usuario, quiero reportar contenido inapropiado para contribuir a una comunidad segura.**

<br>

### Criterios de aceptación

<br>

- Puedo seleccionar un motivo.
- El reporte queda registrado.
- Los moderadores pueden revisarlo.
- El sistema almacena su estado.

<br>

---

<br>

## H8.3 - Suspensión de usuarios

<br>

**Como administrador, quiero suspender usuarios que incumplen las normas para proteger la comunidad.**

<br>

### Criterios de aceptación

<br>

- Puedo suspender una cuenta.
- Puedo restaurarla.
- Existe un historial de sanciones.
- Las cuentas suspendidas no pueden iniciar sesión.

<br>

---

<br>

# Reparto del Trabajo

<br>

## Persona 1 - Estadísticas y exportación

<br>

### Historias asignadas

<br>

- H1.10 Estadísticas.
- H1.11 Exportar datos.

<br>

### Tareas

<br>

#### Backend

<br>

- Endpoint de estadísticas.
- Cálculo de géneros favoritos.
- Filtro temporal.
- Generación de archivo de exportación.

<br>

#### Frontend

<br>

- Panel de estadísticas.
- Selector de periodo.
- Botón de exportación.
- Descarga de archivos.

<br>

---

<br>

## Persona 2 - Estados y actividad

<br>

### Historias asignadas

<br>

- H1.1 Estados.
- H4.5 Historial de actividad.

<br>

### Tareas

<br>

#### Backend

<br>

- Persistencia de historial.
- Registro automático de acciones.
- Reflejar estado en listas y perfil.

<br>

#### Frontend

<br>

- Visualización de estados.
- Historial cronológico.
- Adaptación de textos según tipo de obra.

<br>

---

<br>

## Persona 3 - Contenido relacionado

<br>

### Historias asignadas

<br>

- H2.4 Obras similares.
- H3.3 Creadores relacionados.

<br>

### Tareas

<br>

#### Backend

<br>

- Búsqueda de obras relacionadas.
- Relaciones entre creadores.
- Identificación de colaboraciones.

<br>

#### Frontend

<br>

- Carrusel de recomendaciones.
- Apartado de colaboradores.
- Enlaces entre creadores.

<br>

---

<br>

## Persona 4 - Funcionalidades sociales

<br>

### Historias asignadas

<br>

- H7.1 Seguir usuarios.
- H7.3 Comentarios.
- H7.4 Me gusta en reseñas.

<br>

### Tareas

<br>

#### Base de datos

<br>

- Seguimientos.
- Comentarios.
- Likes.

<br>

#### Backend

<br>

- Endpoints de seguimiento.
- CRUD de comentarios.
- Gestión de likes.

<br>

#### Frontend

<br>

- Botón seguir/dejar de seguir.
- Sistema de comentarios.
- Botón de me gusta.

<br>

---

<br>

## Persona 5 - Moderación y validación

<br>

### Historias asignadas

<br>

- H1.3 Editar obra.
- H8.1 Moderación.
- H8.2 Reportes.
- H8.3 Suspensión de usuarios.

<br>

### Tareas

<br>

#### Backend

<br>

- Modificación de obras.
- Justificación de validaciones.
- Registro de reportes.
- Gestión de sanciones.

<br>

#### Frontend

<br>

- Formulario de edición.
- Panel de moderación.
- Gestión de reportes.
- Vista de sanciones.

<br>

---

<br>

# Trabajo conjunto

<br>

### Testing e integración

<br>

Todos los integrantes colaborarán en:

<br>

- Pruebas unitarias.
- Pruebas de integración.
- Corrección de errores.
- Revisión de seguridad.
- Revisión de permisos.
- Optimización de consultas.
- Corrección de diseño responsive.
- Preparación de la demo final.

<br>

---

<br>

# Cronograma sugerido

<br>

## Semana 1

<br>

### Días 1-2

<br>

- Diseño de estadísticas.
- Diseño del sistema de exportación.
- Diseño de historial de actividad.
- Diseño de seguimiento y comentarios.
- Diseño de reportes y sanciones.

<br>

### Días 3-5

<br>

- Desarrollo backend principal.
- Desarrollo de entidades y repositorios.
- Desarrollo de endpoints.
- Pruebas iniciales.

<br>

---

<br>

## Semana 2

<br>

### Días 6-8

<br>

- Desarrollo frontend.
- Integración completa.
- Ajustes de permisos.
- Corrección de errores.

<br>

### Días 9-10

<br>

- Testing completo.
- Optimización de rendimiento.
- Revisión de historias de usuario.
- Preparación de presentación y memoria.
- Congelación de cambios y versión final.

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
