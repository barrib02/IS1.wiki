# Sprint 1 - Retrospectiva del equipo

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

## Conclusión

El Sprint 2 ha mostrado una evolución positiva en la forma de trabajar del equipo. La colaboración, la integración de código y la autonomía de los miembros han mejorado respecto al Sprint anterior, permitiendo completar cuatro historias (H1.1, H1.4, H1.5 y H2.2), aunque las mejoras avanzadas de interfaz quedaron sin hacer. Aunque todavía existen aspectos mejorables relacionados con la planificación, las dependencias entre tareas y la comunicación de bloqueos, el equipo ha demostrado una buena capacidad de adaptación y resolución de problemas. La experiencia adquirida durante este Sprint permitirá afrontar los siguientes ciclos de desarrollo con una organización más eficiente y una mejor coordinación entre sus integrantes.

# Sprint 3 - Retrospectiva del equipo

## ¿Qué ha ido bien?

**Seguimiento de las acciones del Sprint 2**

Pusimos en práctica lo que nos habíamos propuesto en la retrospectiva anterior.

- Al empezar el sprint creamos las pruebas unitarias de todo el código existente, corrigiendo la carencia que detectamos en el Sprint 2.
- Después fuimos probando cada funcionalidad nueva antes de darla por terminada.
- Revisamos las historias de usuario y la gestión de riesgos de cara a la revisión de calidad.

**Cierre ordenado del sprint**

Los últimos días los dedicamos a cerrar el trabajo en lugar de abrir cosas nuevas.

- Nos centramos en la integración, las pruebas manuales y la preparación de la demo.
- Las personas 1 y 2 terminaron todas las historias que tenían asignadas.

**Apoyo dentro del equipo**

Aun con las dificultades, el equipo se apoyó para sacar el sprint adelante.

- La Persona 5 no pudo programar, pero se encargó de la documentación y ayudó a sus compañeros en varias sesiones de trabajo.
- El resto del equipo mantuvo el ritmo y se repartió la carga para compensar.

**Daily scrum útiles**

- Los daily recogen con claridad lo que hicimos y lo que íbamos a hacer.
- Nos han servido de base para preparar este cierre.

## ¿Qué no ha ido tan bien?

**Un equipo no disponible, otra vez**

Es el segundo sprint seguido en el que un miembro se queda sin portátil operativo.

- Seguimos sin un plan de contingencia para estos casos.
- Todo el trabajo de la Persona 5 (UX, rendimiento y diseño) se quedó sin hacer y no lo reasignamos a nadie.

**Historias grandes sin dividir**

Las tres historias de tamaño Grande que planificamos (H1.3, H1.8 y H1.10) no se cerraron por completo.

- Las personas 3 y 4 acabaron cargando con las historias más pesadas.
- Las únicas historias que cerramos del todo fueron Pequeñas o Medianas.

**Dependencias no identificadas**

La H1.3 necesita que exista la validación de obras, así que tuvimos que empezar la H8.1, que no estaba planificada.

- Esto consumió tiempo de la Persona 4.
- Es justo el tipo de fallo que queríamos evitar con la revisión de dependencias que nos marcamos en el Sprint 2.

**Sprint sobredimensionado y con poca planificación**

Nos comprometimos con más trabajo del que el equipo podía asumir.

- Planificamos 10 historias, 8 mejoras técnicas y la importación del catálogo, con una persona que no podía desarrollar.
- El cronograma solo cubría la primera semana, sin hitos de integración ni de revisión de criterios de aceptación.
- La H1.10 dependía de la H1.8 y quedó para los últimos días.

**Seguimiento irregular**

- Los criterios pendientes de la H1.3 y la H8.1 los detectamos tarde, casi al final del sprint.
- No hay registro de daily entre el 9 y el 13 de noviembre.

## ¿Qué hemos aprendido?

- Una historia Grande tiene que dividirse en entregables más pequeños para poder cerrarla dentro del sprint.
- Antes de comprometer una historia hay que revisar de cuáles depende, como nos ha pasado con la subida de obras y la validación.
- Un problema que se repite necesita un plan concreto, no basta con anotarlo en la retrospectiva.
- Es mucho más barato detectar un criterio de aceptación pendiente cada pocos días que descubrirlo el último día.
- Si el trabajo de una persona depende de que los demás terminen la integración, se queda bloqueado casi por completo.

## Acciones de mejora para el próximo Sprint

**1. Plan de contingencia de equipos**

Acordar una alternativa por si alguien se queda sin portátil (equipo compartido, ordenadores de la universidad o un entorno en la nube) y reasignar sus tareas desde el primer día.

**2. Dividir las historias Grandes**

Separar las historias grandes en entregables más pequeños. Por ejemplo, la H1.10 puede dividirse en contadores, géneros favoritos, filtro temporal y panel visual.

**3. Revisar las dependencias al planificar**

Anotar en cada historia cuáles necesita para poder hacerse y reservar tiempo para el trabajo pendiente de la H8.1.

**4. Cronograma completo con hitos**

Planificar todo el sprint, no solo la primera semana, con un punto de integración a mitad y una revisión de los criterios de aceptación en cada daily.

**5. Cerrar primero lo pendiente**

Terminar la edición de la H1.3, el progreso en el perfil de la H1.8 y la justificación y la notificación de la H8.1 antes de empezar historias nuevas.

**6. Ajustar el compromiso**

Adaptar la carga del sprint a la capacidad real del equipo y repartir mejor las historias Grandes.

## Conclusión

Como equipo hemos mejorado en pruebas, en el cierre del sprint y en el apoyo mutuo, y hemos entregado la mayoría de las historias planificadas. Lo que más nos toca trabajar es la contingencia ante imprevistos personales, que ya se repite desde el Sprint 2, la división de historias grandes y la identificación de dependencias antes de comprometer el sprint. Con estas acciones afrontamos el Sprint 4 con una planificación más realista.


# Sprint 4 - Retrospectiva del equipo

## ¿Qué ha ido bien?

1. Hemos conseguido integrar correctamente las tres APIs externas.
2. Hemos avanzado en el desarrollo de las historias de usuario.
3. Hemos mejorado la organización y reutilización del código.
4. Hemos utilizado una rama de pruebas y copias de seguridad para evitar comprometer la base de datos principal.
5. Hemos realizado pruebas durante el desarrollo, permitiendo detectar y corregir errores.
6. Hemos mejorado el diseño y la experiencia de usuario de Shelfie.
7. Hemos conseguido adaptar las funcionalidades existentes a las nuevas incorporaciones.

## ¿Qué no ha ido tan bien?

1. La planificación del tiempo destinado a las tareas de mayor complejidad.
2. La coordinación entre los integrantes del equipo cuando existen funcionalidades dependientes entre sí.
3. La realización de pruebas de integración durante todo el sprint.
4. La organización de los cambios en archivos y funcionalidades compartidas.
5. La distribución del tiempo destinado a la revisión general de la aplicación.

## ¿Qué hemos aprendido?

- La coordinación del equipo es clave cuando varias funcionalidades dependen entre sí.
- Las pruebas continuas y la planificación de las integraciones evitan problemas, sobre todo con servicios externos que afectan a gran parte de la aplicación.

## Acciones de mejora para el próximo Sprint

1. Identificar las dependencias entre tareas antes de comenzar su desarrollo.
2. Realizar pruebas de integración de forma progresiva.
3. Mejorar la comunicación entre los integrantes del equipo.
4. Continuar utilizando entornos de prueba y copias de seguridad.
5. Reservar tiempo suficiente para la revisión y corrección de errores antes de la entrega.
6. Mantener actualizados los Daily Scrum y el tablero Kanban.
7. Reconsiderar el tamaño de las tareas para saber cuánto nos van a tomar y si son más grandes de lo que pensamos.

### Seguimiento de las acciones de mejora

| Acción | Responsable | Fecha límite | Indicador de cumplimiento |
|---|---|---|---|
| Identificar las dependencias antes de empezar | Álvaro Mota | Planificación del Sprint 5 | Cada historia del planning lista las historias de las que depende |
| Pruebas de integración progresivas | Iyán Díaz | Mitad del Sprint 5 | Al menos una sesión de integración antes de la review |
| Reservar tiempo para revisión y corrección | Paula Martínez | Últimos días del Sprint 5 | Días de revisión marcados en el cronograma |
| Mantener Daily Scrum y Kanban al día | Alba Rodríguez | Todo el sprint | Una entrada de daily por cada día de trabajo |
| Reconsiderar el tamaño de las tareas | Beatriz de Arriba | Planificación del Sprint 5 | Escala en horas de [Estimación y métricas](Estimaci%C3%B3n-y-m%C3%A9tricas) aplicada a cada historia |

## Conclusión

El Sprint 4 ha supuesto un avance importante en el desarrollo de Shelfie, tanto por las funcionalidades implementadas como por la complejidad de las tareas realizadas.

Una de las principales dificultades ha sido la integración de las APIs externas, debido a la gran cantidad de información que necesitábamos obtener y adaptar a nuestra aplicación. Además, ha sido necesario modificar diferentes funcionalidades para garantizar que las obras externas pudieran enlazarse correctamente con sus fichas desde cualquier apartado de la web, como los perfiles, las listas, los favoritos, el buscador y las recomendaciones.

Como principal aprendizaje, destacamos la importancia de la coordinación del equipo, las pruebas continuas y la planificación de las integraciones entre funcionalidades, especialmente cuando se trabaja con servicios externos que afectan a gran parte de la aplicación.

# Sprint 5 - Retrospectiva del equipo

## ¿Qué ha ido bien?

**Planificación con datos reales**

- La planificación del Sprint 5 usó por primera vez una *Definition of Ready*, anotó las dependencias entre historias (H8.2 y H8.3 dependen de la H8.1; la H5.2, de la H5.1; la H9.2 y la H9.3, de la H9.1), fijó un umbral para recortar historias a mitad de sprint y calculó la capacidad con la velocidad de los sprints anteriores.
- Dividimos una historia que no cabía: la parte pendiente de la H8.1 (nombrar moderadores) pasó a ser la H8.4.

**Pruebas**

- Se escribieron pruebas con cada funcionalidad nueva y se llegó a 895 casos y un 80 % de cobertura de instrucciones. Las pruebas ayudaron a localizar errores rápido.
- Se midió la cobertura con JaCoCo y se documentaron en [PRUEBAS.md](https://github.com/barrib02/IS1/blob/main/docs/PRUEBAS.md) las partes sin prueba propia y por qué.

**Revisión y cierre**

- La revisión cruzada de funcionalidades permitió encontrar enseguida los fallos de niveles, logros y moderadores y corregirlos entre dos personas.
- Al terminar el desarrollo se hizo una auditoría de los criterios de aceptación de las 54 historias, que encontró cinco desviaciones que se corrigieron antes de la entrega.
- Mejoramos el rendimiento del buscador (un 97,5 % menos de tiempo en las búsquedas repetidas) y la accesibilidad.

## ¿Qué no ha ido tan bien?

**Integrar sin probar con el resto**

- La parte de niveles, logros y moderadores se subió sin haberla probado con la aplicación completa y no funcionaba: nombre de script distinto del del HTML, estilos mal colocados y una página que faltaba.
- Dos peticiones simultáneas intentaban guardar los mismos datos y la base de datos compartida mantenía una restricción antigua: es el riesgo R4 de la gestión de riesgos, que volvió a materializarse.

**Criterios de aceptación comprobados tarde**

- Cinco criterios no se cumplían (permisos de H1.12 y H1.13, nombre de usuario único, géneros favoritos, mantener la sesión y obras destacadas) y los detectamos al final, justo lo que el riesgo R10 y la acción del Sprint 3 («revisar los criterios en cada daily») querían evitar.

**Documentación desactualizada al final**

- Varias páginas de la Wiki se quedaron desfasadas respecto al código (estados «Pendiente» de historias ya terminadas, el nombre del Product Owner sin rellenar en el Backlog y la página de gestión de riesgos sobrescrita por una copia de la planificación) y hubo que corregirlas al preparar la entrega.
- Algunas *issues* de GitHub de historias ya terminadas siguieron abiertas, y los *Daily Scrum* tienen huecos (7/12 y del 9 al 12/12).

## ¿Qué hemos aprendido?

- Una parte nueva hay que probarla integrada y con la base de datos real antes de subirla, y avisar al equipo cuando cambia el modelo de datos.
- Los criterios de aceptación se comprueban en cada daily, historia a historia, no al final del sprint.
- Con una base de datos compartida, los cambios en nombres de enumerados o en restricciones requieren coordinar el cambio y anotar la instrucción SQL.
- La documentación de gestión también necesita *Definition of Done*: una historia no está cerrada hasta que lo dice el Backlog y la *issue* de GitHub.

## Acciones de mejora para un próximo proyecto

- Convertir en parte de la *Definition of Done* de cada historia las comprobaciones que se dejaron para el final: probar la parte nueva integrada y con la base de datos real, y comprobar los criterios de aceptación en cada daily.
- Anotar la instrucción SQL y avisar al equipo cuando cambie el modelo de datos o una restricción de la base de datos compartida.
- No cerrar una historia hasta que lo diga el Backlog y la *issue* de GitHub, y mantener la documentación al día durante el sprint.

### Seguimiento de las acciones del Sprint 4

| Acción | Responsable | Valoración al cierre del Sprint 5 |
|---|---|---|
| Identificar las dependencias antes de empezar | Álvaro Mota | Cumplida: la planificación del Sprint 5 anota las dependencias de cada historia. |
| Pruebas de integración progresivas | Iyán Díaz | Parcial: hubo revisión cruzada, pero la integración conjunta del 13/12 llegó cuando ya estaba todo subido. |
| Reservar tiempo para revisión y corrección | Paula Martínez | Cumplida: el cronograma reservó los últimos días y la revisión de criterios del 13 al 16/12 encontró cinco desviaciones. |
| Mantener Daily Scrum y Kanban al día | Alba Rodríguez | Parcial: hay *daily* de los días 4, 5, 6, 8 y 13/12, pero no de los demás. |
| Reconsiderar el tamaño de las tareas | Beatriz de Arriba | Parcial: la escala en horas se definió y las historias de Sprint 5 llevan tamaño, pero la capacidad se siguió calculando en número de historias. |

## Conclusión

El Sprint 5 es el primero que cierra lo que prometió: todas las historias comprometidas están terminadas y con pruebas. Los problemas de este sprint ya no son de planificación, sino de **integración y de cierre**: subir sin probar con el resto, comprobar los criterios al final y dejar la documentación para el último día. Son los mismos aprendizajes de los sprints anteriores (probar antes, comprobar los criterios a lo largo del sprint, coordinar los cambios en la base de datos) y, para un próximo proyecto, el cambio más rentable sería convertir esas comprobaciones en parte de la *Definition of Done* de cada historia.
