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

**Definición insuficiente de requisitos técnicos**
Aunque los requisitos funcionales estaban claros, algunos detalles de implementación no se analizaron en profundidad antes de comenzar el desarrollo.

Esto provocó cambios estructurales una vez iniciado el Sprint.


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

**3. Completar las funcionalidades pendientes**
Priorizar:
- Gestión de estados.
- Valoraciones.
- Reseñas.
- Integración completa con el frontend.

**4. Incrementar las pruebas de integración**
Realizar pruebas más frecuentes entre backend y base de datos para detectar incidencias cuanto antes.

## Conclusión
El Sprint puede considerarse positivo, ya que se han completado los elementos fundamentales de la infraestructura técnica y se dispone de una base estable sobre la que seguir construyendo la aplicación. La principal incidencia detectada fue el diseño inicial del sistema de estados, que obligó a replantear parte del trabajo realizado. Sin embargo, se identificó una solución adecuada mediante la creación de la entidad EstadoObraUsuario, cuya implementación se continuará durante el próximo Sprint. El equipo finaliza el Sprint con una mejor comprensión del dominio del problema y con una arquitectura más preparada para soportar las funcionalidades futuras.
















