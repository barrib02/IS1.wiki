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

### H1.5 - Reseñas
Debido a la prioridad dada a la integración de la base de datos y al rediseño del sistema de estados, la funcionalidad de reseñas no pudo abordarse completamente durante este Sprint.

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