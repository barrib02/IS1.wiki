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
# Sprint 2 - Retrospectiva del equipo

## ¿Qué ha ido bien?

### Buena colaboración entre los miembros del equipo

Durante el Sprint se ha observado una mayor coordinación entre los integrantes del equipo en comparación con el Sprint anterior.

- Los miembros del equipo han mantenido una comunicación más frecuente.
- Se han resuelto dudas técnicas de forma colaborativa.
- Las tareas se han distribuido de manera equilibrada entre los distintos integrantes.
- Ha existido predisposición para ayudar cuando algún miembro encontraba dificultades.

### Mejor uso de Git y GitHub

El equipo ha mejorado la gestión del código fuente y la integración de cambios.

- Se han realizado commits con mayor frecuencia.
- La integración del trabajo individual se ha realizado de forma más continua.
- Los conflictos surgidos durante los merges se han resuelto satisfactoriamente.
- Se ha adquirido una mayor familiaridad con el flujo de trabajo basado en ramas.

### Mayor autonomía en el desarrollo

Los miembros del equipo han mostrado una mayor capacidad para resolver incidencias técnicas sin necesidad de rehacer continuamente la planificación.

- Se han investigado soluciones de manera independiente.
- Se ha mejorado la capacidad para depurar errores.
- Las dificultades encontradas no han bloqueado completamente el avance del Sprint.

### Compromiso con los objetivos del Sprint

A pesar de las dificultades técnicas, el equipo ha mantenido el foco en completar las historias de usuario más importantes.

- Se ha priorizado el trabajo en las funcionalidades esenciales.
- Se han realizado esfuerzos adicionales para completar las tareas previstas.
- La implicación general del equipo ha sido positiva.

## ¿Qué no ha ido tan bien?

### Estimaciones poco precisas

El equipo todavía se encuentra adquiriendo experiencia para estimar correctamente la carga de trabajo.

Como consecuencia:

- Algunas tareas requirieron más tiempo del inicialmente previsto.
- Fue necesario reorganizar prioridades durante el Sprint.
- Quedó menos tiempo disponible para tareas secundarias y mejoras.

## Falta de pruebas unitarias.
- Hubo fallos en el código y al no tener pruebas unitarias se tardó más en detectar esos fallos.

## ¿Qué hemos aprendido?

- La comunicación temprana de los problemas permite encontrar soluciones más rápidas.
- Las integraciones frecuentes facilitan el trabajo en equipo y reducen conflictos posteriores.
- Dividir tareas grandes en actividades más pequeñas mejora el seguimiento del progreso.
- Es importante identificar dependencias entre historias de usuario antes de comenzar el Sprint.
- Compartir conocimientos técnicos entre los miembros del equipo aumenta la autonomía grupal.

## Acciones de mejora para el próximo Sprint

### 1. Incrementar la comunicación durante el desarrollo

Realizar seguimientos más frecuentes para detectar bloqueos antes de que afecten al progreso del Sprint.

### 2. Revisar dependencias antes de comenzar las tareas

Identificar qué historias dependen de otras para organizar mejor la planificación.

### 3. Mejorar las estimaciones

Descomponer las tareas complejas en actividades más pequeñas para estimar el esfuerzo con mayor precisión.

### 4. Compartir conocimiento técnico

Fomentar que los miembros del equipo expliquen soluciones y problemas encontrados para que el conocimiento no quede centralizado en una sola persona.

### 5. Aumentar las pruebas unitarias:
Incluir al menos un número considerable de pruebas unitarias para confirmar que el código hace lo que corresponde.

## Conclusión

El Sprint 2 ha mostrado una evolución positiva en la forma de trabajar del equipo. La colaboración, la integración de código y la autonomía de los miembros han mejorado respecto al Sprint anterior, permitiendo completar la mayor parte de los objetivos previstos. Aunque todavía existen aspectos mejorables relacionados con la planificación, las dependencias entre tareas y la comunicación de bloqueos, el equipo ha demostrado una buena capacidad de adaptación y resolución de problemas. La experiencia adquirida durante este Sprint permitirá afrontar los siguientes ciclos de desarrollo con una organización más eficiente y una mejor coordinación entre sus integrantes.

