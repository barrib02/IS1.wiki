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

# Sprint 3 - Planificación

## Objetivo del Sprint

Mejorar la experiencia de usuario, enriquecer la información disponible en las fichas técnicas y ampliar las funcionalidades de descubrimiento y gestión de contenido.

Al finalizar el Sprint el usuario podrá:

- Buscar usuarios y listas públicas.
- Registrar el progreso de una obra.
- Subir obras propias a la plataforma.
- Consultar fichas técnicas más completas.
- Personalizar mejor su perfil.
- Disfrutar de una interfaz más intuitiva y atractiva.

---

# Historias de Usuario Incluidas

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

## H2.6 - Consultar listas públicas de otros usuarios

**Como usuario, quiero consultar las listas públicas de otros usuarios para encontrar nuevas recomendaciones.**

### Criterios de aceptación

- Puedo acceder a listas públicas.
- Puedo abrir las fichas de las obras que contienen.
- Puedo ver quién creó la lista.
- Las listas muestran una descripción.

---

## H3.1 - Ficha de creador

**Como usuario, quiero acceder a la ficha de un creador desde una obra para conocer más información sobre él.**

### Criterios de aceptación

- El nombre del creador es un enlace.
- La ficha incluye una fotografía.
- La ficha incluye una biografía.
- La ficha muestra sus obras relacionadas.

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

## H11.1 - Consistencia visual

**Como usuario, quiero que la interfaz sea consistente en toda la aplicación para navegar más fácilmente.**

### Criterios de aceptación

- Los elementos de navegación mantienen la misma disposición.
- Los colores y estilos son consistentes.
- Los resultados utilizan el mismo formato visual.
- Las fichas técnicas siguen una estructura común.

---

## Mejoras técnicas incluidas

### Mejora del buscador

- Búsqueda al pulsar Enter.
- Mostrar obras automáticamente antes de realizar una búsqueda.
- Posibilidad de buscar usuarios y listas públicas.

### Mejora de fichas técnicas

- Mostrar géneros de las obras.
- Incorporar más información obtenida automáticamente.
- Incluir enlaces a los creadores.
- Mostrar obras relacionadas del creador.

### Mejora de valoraciones

- Sustituir el sistema numérico por valoración mediante estrellas.

### Mejora de navegación

- Acceso rápido al perfil mediante avatar en la esquina superior derecha.
- Inclusión de logotipo corporativo en la página principal.

### Optimización

- Revisar consultas y peticiones para mejorar el rendimiento general de la aplicación.

---

# Reparto del Trabajo

## Persona 1 - Subida de obras

### Historia asignada

H1.3 - Subir obra

### Tareas

#### Base de datos

- Crear entidad para obras enviadas por usuarios.
- Gestionar estado de validación.

#### Backend

- Endpoint para crear obra.
- Endpoint para editar obra.
- Endpoint para consultar estado.

#### Frontend

- Formulario de creación.
- Formulario de edición.
- Pantalla de seguimiento.

#### Testing

- Creación de obras.
- Modificación de obras.
- Validación de permisos.

### Dependencias

Ninguna.

---

## Persona 2 - Descubrimiento de contenido

### Historias asignadas

- H2.6 Listas públicas
- Mejoras del buscador

### Tareas

#### Backend

- Búsqueda de usuarios.
- Búsqueda de listas públicas.
- Mostrar contenido inicial.

#### Frontend

- Resultados de usuarios.
- Resultados de listas.
- Búsqueda mediante Enter.

#### Testing

- Búsquedas múltiples.
- Búsquedas vacías.
- Acceso a listas encontradas.

### Dependencias

Sistema de usuarios.

---

## Persona 3 - Progreso de obras

### Historia asignada

H1.8 - Registrar progreso

### Tareas

#### Base de datos

- Entidad de progreso.
- Relación usuario-obra.

#### Backend

- Registrar progreso.
- Modificar progreso.
- Consultar progreso.

#### Frontend

- Componente de progreso.
- Visualización dentro de la ficha.

#### Testing

- Libros.
- Series.
- Videojuegos.

### Dependencias

Sistema de estados existente.

---

## Persona 4 - Creadores y fichas técnicas

### Historias asignadas

- H3.1 Ficha de creador
- Mejora de fichas técnicas

### Tareas

#### Backend

- Obtener información de creadores.
- Relacionar obras y creadores.
- Incorporar géneros.

#### Frontend

- Enlaces a creadores.
- Página de creador.
- Obras relacionadas.

#### Testing

- Navegación entre obras y creadores.
- Visualización de géneros.
- Comprobación de enlaces.

### Dependencias

Datos de obras existentes.

---

## Persona 5 (Nadia) - Perfil, UX, integración y documentación

### Historias asignadas

- H4.2 Foto de perfil.
- H4.4 Banner.
- H11.1 Consistencia visual.

### Tareas de desarrollo

#### Frontend

- Subida de foto de perfil.
- Subida de banner.
- Avatar de acceso rápido al perfil.
- Sistema de estrellas.
- Creación e integración del logotipo.
- Unificación visual de la aplicación.

#### Optimización

- Revisión de rendimiento.
- Detección de consultas lentas.
- Apoyo en integración.

### Tareas de documentación

- Actualización del Product Backlog.
- Actualización del Sprint Backlog.
- Elaboración de Sprint Review.
- Elaboración de Sprint Retrospective.
- Preparación de la demo final.

### Dependencias

Ninguna.

---

# Cronograma sugerido

## Semana 1

### Días 1-2

- Diseño de nuevas entidades.
- Diseño de interfaz.
- Preparación de integración.

### Días 3-5

- Desarrollo individual de historias.
- Pruebas unitarias.
- Integración progresiva.

## Semana 2

### Días 6-8

- Integración frontend-backend.
- Corrección de incidencias.
- Optimización de rendimiento.

### Días 9-10

- Testing funcional completo.
- Revisión visual de la plataforma.
- Documentación.
- Preparación de la presentación.

---

# Definición de Hecho

Una historia se considerará terminada cuando:

- El código esté subido al repositorio.
- Cumpla todos los criterios de aceptación.
- Haya sido revisada por otro miembro del equipo.
- No presente errores críticos.
- Esté integrada en la rama principal.
- Existan pruebas funcionales satisfactorias.
- La documentación esté actualizada.

---

# Resultado esperado al finalizar el Sprint

El usuario podrá:

✅ Buscar usuarios y listas públicas.

✅ Registrar el progreso de una obra.

✅ Subir obras a la plataforma.

✅ Consultar información ampliada de obras y creadores.

✅ Personalizar su perfil con imagen y banner.

✅ Utilizar valoraciones mediante estrellas.

✅ Acceder rápidamente a su perfil.

✅ Disfrutar de una interfaz más atractiva y consistente.

✅ Navegar por una aplicación más rápida y optimizada.

Este Sprint se centra en enriquecer la experiencia del usuario y preparar una versión más completa y visualmente atractiva para la presentación final del proyecto.
