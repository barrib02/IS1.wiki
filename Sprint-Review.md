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
