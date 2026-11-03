# Sprint 1

## ¿Qué ha ido bien? 

**Desarrollo de la base técnica del proyecto**
Durante el Sprint se ha conseguido establecer una base sólida para el desarrollo futuro de la aplicación:
- Configuración e integración de PostgreSQL con Spring Boot.
- Creación de entidades, repositorios y servicios mediante JPA.
- Implementación de la arquitectura backend inicial.
- Creación de los principales endpoints necesarios para consultar información de obras.

**Funcionalidad de búsqueda**
Se ha implementado una primera versión funcional del buscador que permite localizar obras por título y recuperar la información almacenada en la base de datos.

**Aprendizaje técnico**
El equipo ha adquirido experiencia práctica en:
- Spring Boot.
- Spring Data JPA.
- PostgreSQL.
- Gestión de repositorios con Git y GitHub.
- Desarrollo de APIs REST.

**Resolución de problemas**
A pesar de las dificultades surgidas durante el Sprint, se consiguieron identificar las causas de los problemas y plantear soluciones viables para continuar el desarrollo.

## ¿Qué no ha ido tan bien? 
**Diseño inicial del sistema de estados**
La principal dificultad del Sprint fue una decisión de diseño tomada al inicio del desarrollo.

Inicialmente se planteó almacenar el estado directamente dentro de la entidad Obra. Sin embargo, posteriormente se detectó que cada usuario debe poder tener un estado diferente para una misma obra, por lo que ese diseño no satisfacía los requisitos reales del sistema.

Como consecuencia:
- Fue necesario replantear parte del modelo de datos.
- Se descartó código que ya había sido implementado.
- Algunas funcionalidades previstas quedaron sin terminar dentro del Sprint.

**Estimación del esfuerzo**
La configuración de la base de datos y la integración con el backend requirieron más tiempo del previsto inicialmente.

Esto redujo el tiempo disponible para completar funcionalidades como:
- Valoraciones.
- Reseñas.
- Integración completa de los estados de usuario.

## ¿Qué hemos aprendido? 
- Es importante dedicar más tiempo al diseño del modelo de datos antes de implementar funcionalidades.
- Los datos personalizados de usuario deben modelarse como relaciones independientes y no como propiedades globales de una obra.
- Realizar revisiones tempranas del diseño puede evitar tener que rehacer parte del trabajo más adelante.
- La integración temprana con la base de datos ayuda a detectar problemas estructurales antes de que afecten a otras partes de la aplicación.

## Acciones de mejora para el próximo Sprint
**1. Finalizar la gestión de estados por usuario**
Continuar el desarrollo de la entidad EstadoObraUsuario, completando la asociación entre usuarios, obras y estados para permitir una gestión personalizada del contenido.

**2. Revisar el modelo de datos antes de implementar nuevas funcionalidades**
Realizar una validación conjunta del diseño de las entidades antes de comenzar a programar para reducir retrabajo.

**3. Incrementar las pruebas de integración**
Realizar pruebas más frecuentes entre backend y base de datos para detectar incidencias cuanto antes.

## Conclusión
El Sprint puede considerarse positivo, ya que se han completado los elementos fundamentales de la infraestructura técnica y se dispone de una base estable sobre la que seguir construyendo la aplicación. La principal incidencia detectada fue el diseño inicial del sistema de estados, que obligó a replantear parte del trabajo realizado. Sin embargo, se identificó una solución adecuada mediante la creación de la entidad EstadoObraUsuario, cuya implementación se continuará durante el próximo Sprint. El equipo finaliza el Sprint con una mejor comprensión del dominio del problema y con una arquitectura más preparada para soportar las funcionalidades futuras.

# Sprint 2

## ¿Qué ha ido bien?

### Implementación de funcionalidades de usuario

Durante este Sprint se ha avanzado significativamente en las funcionalidades que permiten la interacción personalizada de los usuarios con las obras:

- Implementación del sistema de estados por usuario (Viendo, Pendiente, Completado, etc.).
- Creación de la relación entre usuarios y obras mediante una entidad específica.
- Desarrollo de endpoints para consultar y modificar estados.
- Persistencia correcta de la información en la base de datos.

### Ampliación del sistema de búsqueda

Se amplió la funcionalidad del buscador incorporando nuevos criterios de filtrado, mejorando la experiencia de navegación y localización de contenido dentro de la plataforma.

- Filtrado por tipo de obra.
- Mejora de las consultas realizadas sobre la base de datos.
- Verificación de resultados mediante pruebas con distintos conjuntos de datos.

### Desarrollo de valoraciones y reseñas

Se completó una primera versión funcional del sistema de valoraciones y reseñas, permitiendo que los usuarios puedan aportar su opinión sobre las obras registradas.

- Creación de las entidades necesarias.
- Implementación de operaciones de creación y consulta.
- Integración con el resto del modelo de datos.

### Mejora del trabajo colaborativo

El equipo consolidó el uso de Git y GitHub durante el desarrollo del Sprint.

- Mayor frecuencia de integración de cambios.
- Resolución de conflictos en ramas compartidas.
- Mejor coordinación entre las distintas tareas asignadas.

## ¿Qué no ha ido tan bien?

### Problemas derivados de modificaciones del modelo de datos

Aunque el rediseño realizado en el Sprint anterior solucionó los problemas conceptuales iniciales, durante la implementación aparecieron nuevas modificaciones que obligaron a adaptar código ya desarrollado.

Como consecuencia:

- Fue necesario actualizar repositorios, servicios y consultas existentes.
- Parte de las pruebas realizadas anteriormente tuvieron que repetirse.
- Algunas tareas requirieron más tiempo del estimado inicialmente.

### Dificultades de integración entre funcionalidades

La integración simultánea de estados, valoraciones y reseñas generó incidencias relacionadas con las relaciones entre entidades.

- Errores de mapeo y persistencia en algunas asociaciones.
- Problemas con consultas JPA complejas.
- Necesidad de realizar pruebas adicionales para validar el comportamiento global del sistema.

### Estimaciones optimistas

Algunas historias de usuario resultaron más complejas de lo previsto debido al número de componentes afectados.

Esto provocó:

- Incremento del tiempo dedicado a depuración.
- Retrasos puntuales en la finalización de determinadas tareas.
- Menor margen para realizar mejoras adicionales de interfaz.

## ¿Qué hemos aprendido?

- Las relaciones entre entidades son tan importantes como las propias entidades y deben diseñarse cuidadosamente desde el inicio.
- Las pruebas de integración permiten detectar errores que no aparecen en pruebas unitarias aisladas.
- Realizar integraciones frecuentes reduce el riesgo de conflictos complejos al final del Sprint.
- Las funcionalidades centradas en el usuario suelen requerir un diseño más detallado de la persistencia de datos.
- La validación temprana de requisitos evita rehacer código cuando aparecen nuevos casos de uso.

## Acciones de mejora para el próximo Sprint

### 1. Incrementar las pruebas funcionales

Realizar pruebas completas de los flujos de usuario para detectar incidencias antes de la integración final.

### 2. Revisar conjuntamente el diseño de nuevas funcionalidades

Antes de comenzar la implementación, validar entre todos los miembros del equipo el impacto que tendrán los cambios sobre las entidades existentes.

### 3. Mejorar la planificación técnica

Identificar con mayor detalle las dependencias entre historias de usuario para estimar de forma más precisa el esfuerzo necesario.

### 4. Continuar refinando la experiencia de usuario

Completar la integración visual de las funcionalidades desarrolladas y mejorar la interacción con el sistema.

## Conclusión

El Sprint 2 puede considerarse satisfactorio, ya que se han desarrollado funcionalidades clave orientadas al usuario, entre ellas la gestión de estados personalizados, las valoraciones y las reseñas de obras. Además, se han ampliado las capacidades de búsqueda y se ha consolidado el trabajo colaborativo dentro del equipo. Aunque surgieron dificultades relacionadas con la integración de las nuevas funcionalidades y con algunos cambios en el modelo de datos, estas incidencias permitieron al equipo adquirir una mejor comprensión de la arquitectura de la aplicación. El Sprint concluye con una versión más completa del sistema y una base sólida para continuar desarrollando funcionalidades avanzadas durante los siguientes incrementos.


















