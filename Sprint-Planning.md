# Sprint 1 - Planificación
 
## Objetivo del Sprint
 
Desarrollar una primera versión funcional de la plataforma que permita a un usuario:
- Buscar una obra.
- Consultar la ficha técnica de una obra.
- Marcar una obra según su estado de consumo.
- Valorar una obra mediante estrellas.
- _Escribir una reseña_. (En caso de que de tiempo)

---
 
# Historias de Usuario Incluidas
 
## H1.2 - Ver ficha técnica de una obra
 
**Como usuario, quiero ver la ficha técnica detallada de una obra para consultar sus datos formales.**
 
### Criterios de aceptación
 
- La ficha incluye los datos relevantes según el tipo de obra.
- La ficha muestra autores, reparto o creadores.
- La ficha muestra mi estado personal sobre la obra.
- La ficha muestra mi valoración si existe.
 
---
 
## H2.2 - Buscador unificado
 
**Como usuario, quiero disponer de un buscador unificado para encontrar obras rápidamente.**
 
### Criterios de aceptación
 
- El buscador admite búsquedas por título.
- El buscador muestra resultados relevantes.
- El buscador permite acceder a las fichas técnicas.
- Los resultados aparecen agrupados por tipo.
 
---
 
## H1.1 - Gestión de estados
 
**Como usuario, quiero marcar una obra con un estado básico para organizar el contenido.**
 
### Estados incluidos en Sprint 1
 
- Quiero ver / leer.
- Visto / leído.
 
### Criterios de aceptación
 
- Puedo cambiar el estado del contenido en cualquier momento.
- El estado se refleja en mi perfil y en mis listas.
- El estado es diferente según el tipo de obra.
 
---
 
## H1.4 - Valoraciones
 
**Como usuario, quiero valorar una obra mediante estrellas para reflejar mi opinión de forma rápida.**
 
### Criterios de aceptación
 
- Puedo asignar entre 0 y 5 estrellas.
- Puedo modificar mi valoración.
- La valoración se guarda en mi perfil.
- La valoración aparece en la ficha de la obra.
 
---
 
## H1.5 - Reseñas (Objetivo secundario)
 
**Como usuario, quiero escribir una reseña de una obra para compartir una opinión más detallada.**
 
### Criterios de aceptación
 
- Puedo escribir una reseña de hasta 200 palabras.
- Puedo editar mi reseña.
- Puedo eliminar mi reseña.
- La reseña aparece en mi perfil.
 
---
 
# Reparto del Trabajo
 
# Persona 1 - Gestión de Obras
 
## Historia asignada
 
### H1.2 - Ficha técnica de obra
 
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
- título
- imagen
- descripción
- autor o creador
- tipo de obra
 
## Dependencias
 
Ninguna.
 
---
 
# Persona 2 - Buscador
 
## Historia asignada
 
### H2.2 - Buscador unificado
 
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
 
---
 
# Persona 3 - Estados
 
## Historia asignada
 
### H1.1 - Gestión de estados
 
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
 
---
 
# Persona 4 - Valoraciones y Reseñas
 
## Historias asignadas
 
### H1.4 - Valoraciones
 
### H1.5 - Reseñas (si hay tiempo)
 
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
 
---
 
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
 
---
 
# Cronograma sugerido
 
## Semana 1
 
### Días 1-2
 
- Configuración del proyecto.
- Diseño de base de datos.
- Creación de modelos.
 
### Días 3-5
 
- Desarrollo individual de funcionalidades.
- Creación de interfaces principales.
 
---
 
## Semana 2
 
### Días 6-8
 
- Integración frontend-backend.
- Corrección de errores.
 
### Días 9-10
 
- Testing completo.
- Documentación.
- Preparación de la presentación.
 
---
 
# Definición de Hecho (Definition of Done)
 
Una historia se considerará terminada cuando:
 
- El código esté subido al repositorio.
- Cumpla todos los criterios de aceptación.
- Haya sido probada por otro miembro del equipo.
- No tenga errores críticos.
- Esté integrada en la rama principal.
 
---
 
# Resultado esperado al finalizar el Sprint
 
El usuario podrá:
 
✅ Buscar obras.
 
✅ Acceder a la ficha de una obra.
 
✅ Ver información detallada de la obra.
 
✅ Marcar una obra como pendiente o completada.
 
✅ Valorar una obra con estrellas.
 
✅ Escribir una reseña (si se completa la historia opcional).
 
Este Sprint constituye el PMV inicial sobre el que se desarrollarán las funcionalidades más avanzadas en los siguientes sprints.