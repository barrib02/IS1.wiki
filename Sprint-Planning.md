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

1. Crear y gestionar listas personalizadas.
2. Añadir y eliminar obras de sus listas.
3. Consultar y editar información básica de su perfil.
4. Ver una ficha técnica de obra completa con información personalizada.
5. Mejorar el buscador incorporando filtros por tipo.
6. Disponer de una base de datos poblada y pruebas automatizadas básicas.

## Historias de Usuario Incluidas

### H1.2 - Ficha técnica de una obra (Ampliación)
**Como usuario, quiero ver una ficha técnica detallada de una obra para consultar sus datos formales y mi interacción personal con ella.**

#### Criterios de aceptación
- La ficha incluye los datos relevantes de la obra.
- La ficha muestra autor o creador.
- La ficha muestra el estado personal del usuario.
- La ficha muestra la valoración del usuario si existe.
- La información se obtiene de la base de datos.

### H1.6 - Crear listas personalizadas
**Como usuario, quiero crear listas personalizadas para organizar mis obras.**

#### Criterios de aceptación
- Puedo asignar un nombre a la lista.
- Puedo indicar si la lista es pública o privada.
- Puedo consultar mis listas desde el perfil.
- Puedo modificar posteriormente los datos de la lista.

### H1.7 - Gestionar obras dentro de listas
**Como usuario, quiero añadir obras a mis listas para organizarlas según mis propios criterios.**

#### Criterios de aceptación
- Puedo añadir una obra a una lista.
- Puedo eliminar una obra de una lista.
- Puedo consultar cuántas obras contiene una lista.
- Los cambios se guardan automáticamente.

### H2.3 - Filtrado de resultados
**Como usuario, quiero filtrar los resultados de búsqueda por tipo de obra para encontrar contenido más fácilmente.**

#### Criterios de aceptación
- Existen filtros para libros.
- Existen filtros para películas.
- Existen filtros para series.
- Existen filtros para videojuegos.
- Los filtros pueden combinarse con la búsqueda por título.

### H4.3 - Biografía de usuario
**Como usuario, quiero escribir una biografía para presentarme ante otros usuarios.**

#### Criterios de aceptación
- Puedo escribir una descripción personal.
- Puedo editarla.
- Se muestra en mi perfil.
- Existe un límite de caracteres.

### H4.5 - Actividad reciente
**Como usuario, quiero ver un resumen de mi actividad reciente para consultar rápidamente mis últimas acciones.**

#### Criterios de aceptación
- Se muestran las últimas valoraciones.
- Se muestran las últimas reseñas.
- Se muestran las últimas obras completadas.
- La información aparece ordenada cronológicamente.

## Reparto del Trabajo

### Persona 1 - Listas Personalizadas
#### Historias asignadas
- H1.6 Crear listas personalizadas.
- H1.7 Gestión de obras dentro de listas.
#### Tareas
**Base de datos**
- Crear entidad Lista.
- Crear entidad ListaObra.
- Crear relaciones con las obras.

**Backend**
- Crear lista.
- Modificar lista.
- Eliminar lista.
- Consultar lista.
- Añadir obra a lista.
- Eliminar obra de lista.

**Endpoints previstos**
1. POST /listas
2. GET /listas/{id}
3. PUT /listas/{id}
4. DELETE /listas/{id}
5. POST /listas/{id}/obras/{obraId}
6. DELETE /listas/{id}/obras/{obraId}

**Frontend**
- Página de listas.
- Formulario de creación.
- Formulario de edición.
- Visualización de las obras contenidas.
- Indicador del número de obras.

**Testing**
- Creación de lista.
- Modificación de lista.
- Añadir una obra.
- Eliminar una obra.

#### Dependencias
Necesita acceso a la entidad Obra.

### Persona 2 - Perfil de Usuario
#### Historias asignadas
- H4.3 Biografía.
- H4.5 Actividad reciente.

#### Tareas
**Base de datos**
- Crear entidad Usuario, con campos iniciales: 
1. id
2. nombre 
3. email
4. biografía

**Backend**
- Obtener perfil.
- Modificar biografía.
- Obtener actividad reciente.

**Endpoints previstos**
1. GET /users/{id}
2. PUT /users/{id} 
3. GET /users/{id}/activity

**Frontend**
- Página de perfil.
- Edición de biografía.
- Visualización de actividad reciente.
- Mostrar reseñas y valoraciones realizadas.

**Testing**
- Edición de biografía.
- Recuperación de actividad.
- Persistencia de cambios.

#### Dependencias
Necesita acceso a valoraciones, reseñas y estados.

### Persona 3 - Ficha Técnica Completa
#### Historias asignadas
- H1.2 Ficha técnica de obra (ampliación).

### Tareas
**Backend**
- Crear DTO: ObraDetalleDTO

_Ejemplo:_

_JSON_
_{_
_"id": 1,_
_"titulo": "Dune",_
_"autor": "Frank Herbert",_
_"descripcion": "...",_
_"tipo": "LIBRO",_
_"generos": ["CIENCIA_FICCION"],_
_"estadoUsuario": "COMPLETADA",_
_"valoracionUsuario": 5_
_}_

- Modificar endpoint: GET /work/{id} para incluir: 
1. Datos completos de obra.
2. Estado del usuario.
3. Valoración del usuario.

**Frontend**
- Actualizar página de obra para mostrar:
1. Información general.
2. Géneros.
3. Estado personal.
4. Valoración del usuario.
5. Accesos rápidos a valoración y cambio de estado.

**Testing**
- Recuperación correcta de datos.
- Obra sin valoración.
- Obra sin estado asignado.

#### Dependencias
Necesita acceso a módulos de estados y valoraciones.

### Persona 4 - Buscador Avanzado
#### Historias asignadas
- H2.2 Buscador unificado (mejora).
- H2.3 Filtrado por tipo.

#### Tareas
**Backend**
- Añadir consultas:
1. findByTipo(TipoObra tipo)
2. findByTituloContainingIgnoreCaseAndTipo(String titulo, TipoObra tipo)
- Actualizar endpoint GET /search?titulo=dune&tipo=LIBRO

**Frontend**
- Añadir filtros por tipo.
- Mostrar resultados agrupados.
- Mantener búsqueda por título.

**Testing**
- Búsqueda filtrada.
- Búsqueda con múltiples resultados.
- Búsqueda sin resultados.
- Búsqueda solo por tipo.

#### Dependencias
Necesita acceso a las obras almacenadas.

### Persona 5 - Integración y Calidad
#### Historias asignadas
- Soporte general del sprint.

#### Tareas
**Base de datos**
- Crear catálogo inicial de datos.

**Testing**
- Crear pruebas unitarias:
1. ObraServiceTest
2. EstadoUsuarioObraServiceTest
3. ValoracionServiceTest
4. ResenaServiceTest
- Crear pruebas de integración: MockMvc

**Integración**
- Verificar PostgreSQL.
- Revisar endpoints.
- Resolver conflictos de Git.
- Ayudar en incidencias técnicas.

**Apoyo al equipo**
- Integrar las ramas.
- Revisar pull requests.
- Preparar la demo final del sprint.

**Dependencias**
Ninguna.

## Cronograma orientativo
### Semana 1
#### Días 1-2
- Diseño de entidades nuevas.
- Diseño de relaciones.
- Creación de repositorios.
- Definición de endpoints.
#### Días 3-5
- Desarrollo backend.
- Desarrollo frontend.
- Pruebas unitarias iniciales.
### Semana 2
#### Días 6-8
- Integración frontend-backend.
- Resolución de incidencias.
- Integración entre módulos.
#### Días 9-10
- Testing final.
- Corrección de bugs.
- Preparación de la demo.
- Actualización de documentación individual.

## Definición de Hecho

Una historia se considerará terminada cuando:
1. El código esté subido al repositorio.
2. Cumpla todos los criterios de aceptación.
3. Haya sido revisada por otro miembro del equipo.
4. No tenga errores críticos.
5. Esté integrada en la rama principal.
6. Funcione correctamente con PostgreSQL.

## Resultado esperado al finalizar el Sprint
✅ Crear listas personalizadas.
✅ Añadir y eliminar obras de listas.
✅ Consultar perfiles de usuario.
✅ Editar biografía.
✅ Ver actividad reciente.
✅ Consultar fichas técnicas completas.
✅ Ver estado y valoración en la ficha.
✅ Buscar obras por título.
✅ Filtrar obras por tipo.
✅ Disponer de pruebas básicas automatizadas.
✅ Tener una base de datos con contenido de prueba estable.