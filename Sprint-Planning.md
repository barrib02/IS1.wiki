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

## H3.1 - Registro e inicio de sesión

**Como usuario, quiero poder registrarme e iniciar sesión para disponer de una cuenta personal y acceder a mis datos.**

### Criterios de aceptación

- El usuario puede registrarse con nombre, correo y contraseña.
- El usuario puede iniciar sesión con sus credenciales.
- La contraseña se almacena de forma segura.
- La sesión se mantiene durante la navegación.

---

## H3.2 - Perfil de usuario

**Como usuario, quiero disponer de un perfil personalizado para mostrar información personal y gestionar mi actividad.**

### Criterios de aceptación

- El perfil muestra nombre de usuario y biografía.
- El usuario puede editar su biografía.
- El perfil muestra obras favoritas.
- El perfil muestra listas creadas por el usuario.
- El perfil muestra valoraciones y reseñas realizadas.

---

## H3.3 - Favoritos

**Como usuario, quiero marcar obras como favoritas para encontrarlas fácilmente más adelante.**

### Criterios de aceptación

- Puedo añadir una obra a favoritos.
- Puedo eliminar una obra de favoritos.
- Los favoritos aparecen en mi perfil.
- Los favoritos se guardan entre sesiones.

---

## H3.4 - Listas personalizadas

**Como usuario, quiero crear listas personalizadas de obras para organizar mejor mi catálogo personal.**

### Criterios de aceptación

- Puedo crear listas.
- Puedo eliminar listas.
- Puedo añadir una obra a una lista.
- Puedo eliminar una obra de una lista.
- Las listas aparecen en mi perfil.

---

## H1.1 - Gestión avanzada de estados

**Como usuario, quiero modificar mis estados de consumo desde la página web para gestionar mejor mi progreso.**

### Estados incluidos

- Quiero ver / leer.
- Viendo / leyendo.
- Visto / leído.
- Abandonado.

### Criterios de aceptación

- Puedo cambiar el estado desde la ficha técnica.
- El cambio se guarda automáticamente.
- El estado aparece actualizado en el perfil.
- El estado es independiente para cada usuario.

---

## H1.4 y H1.5 - Valoraciones y reseñas personalizadas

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

- Puedo filtrar por tipo de obra.
- Los filtros se pueden combinar con el buscador.
- Los resultados se actualizan correctamente.

---

## H2.4 - Autocompletado

**Como usuario, quiero recibir sugerencias mientras escribo para encontrar obras de forma más rápida.**

### Criterios de aceptación

- El buscador muestra sugerencias en tiempo real.
- Las sugerencias coinciden con títulos existentes.
- Puedo acceder directamente a una obra desde una sugerencia.

---

## H4.1 - Mejora visual de la plataforma

**Como usuario, quiero una interfaz visual más agradable para mejorar la experiencia de uso.**

### Criterios de aceptación

- El diseño es consistente en todas las páginas.
- Los resultados de búsqueda tienen un formato uniforme.
- La ficha técnica presenta correctamente toda la información.
- La aplicación es usable desde dispositivos móviles.

---

## H5.1 - Base de datos compartida

**Como desarrollador, quiero una base de datos compartida para facilitar el desarrollo colaborativo.**

### Criterios de aceptación

- Todos los miembros pueden conectarse a la misma base de datos.
- La información es persistente.
- La configuración queda documentada.

---

## H5.2 - Ampliación del catálogo

**Como usuario, quiero disponer de más contenido para explorar la plataforma.**

### Criterios de aceptación

- La base de datos contiene un número significativo de obras.
- Las obras incluyen información básica completa.
- Las obras pueden aparecer en el buscador y en las fichas técnicas.

---

# Reparto del Trabajo

## Persona 1 - Usuarios y Autenticación

### Historia asignada

H3.1 - Registro e inicio de sesión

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
- H3.3 Favoritos
- H3.4 Listas personalizadas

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

- H1.1 Gestión avanzada de estados
- H1.4 Valoraciones
- H1.5 Reseñas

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

H4.1 Mejora visual de la plataforma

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

## Persona 6 - Integración, Base de Datos y Calidad

### Historias asignadas

- H5.1 Base de datos compartida
- H5.2 Ampliación del catálogo

### Tareas

#### Infraestructura

- Configurar PostgreSQL compartido.
- Documentar acceso para el equipo.
- Mantener entorno común.

#### Datos

- Introducir nuevas obras.
- Validar la calidad de los datos.
- Comprobar integridad de relaciones.

#### Testing

- Pruebas de integración.
- Verificación de criterios de aceptación.
- Preparación de la demo.

### Dependencias

Necesita coordinación con todos los miembros.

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

✅ Registrarse e iniciar sesión.

✅ Disponer de un perfil personalizado.

✅ Añadir obras favoritas.

✅ Crear listas personalizadas.

✅ Gestionar estados directamente desde la web.

✅ Guardar valoraciones y reseñas asociadas a su perfil.

✅ Buscar obras utilizando filtros.

✅ Utilizar autocompletado en el buscador.

✅ Acceder a una interfaz más cuidada y moderna.

✅ Consultar un catálogo más amplio de obras.

✅ Utilizar una base de datos compartida entre todo el equipo.

Este Sprint constituye un producto mínimo viable.