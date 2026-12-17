# Gestión de Riesgos
 
## 1. Introducción
 
En cualquier proyecto pueden surgir imprevistos que compliquen el trabajo: retrasos, fallos técnicos, compañeros que no pueden trabajar con normalidad, etc. La gestión de riesgos consiste en pensar en ellos antes de que ocurran, decidir cuáles son los más importantes y tener claro qué hacer para evitarlos o, si pasan igualmente, para que afecten lo menos posible. Nuestro enfoque es preventivo: no esperamos a que algo falle para reaccionar.
 
Este documento sigue la estructura de un plan de Reducción, Supervisión y Gestión del Riesgo (RSGR). Para cada riesgo explicamos tres cosas:
 
- **Reducción:** qué hacemos para que el riesgo no llegue a ocurrir y qué alternativas dejamos preparadas.
- **Supervisión:** cómo comprobamos si el riesgo se está haciendo realidad y si las medidas de reducción se están aplicando y funcionan.
- **Gestión:** qué hacemos si el riesgo ocurre finalmente.
 
Al ser un proyecto académico, nos centramos en dos tipos de riesgos:
 
- **Del proyecto:** planificación, reparto de tareas, disponibilidad del equipo y cumplimiento de requisitos.
- **Técnicos:** diseño de los datos, base de datos, comunicación entre las partes de la aplicación y pruebas.
 
No hemos tenido en cuenta los riesgos de negocio, como la competencia o las ventas, porque no encajan con el contexto del proyecto.
 
La lista empezó con 10 riesgos. Tras tres sprints la hemos revisado con lo que nos ha pasado de verdad: hemos subido la probabilidad de los riesgos que se han repetido, hemos bajado la de los que hemos controlado y hemos añadido dos nuevos que no habíamos previsto.
 
## 2. Priorización de riesgos del proyecto
 
Para cada riesgo estimamos la **probabilidad** de que ocurra y el **impacto** que tendría, en tres niveles: baja (1), media (2) y alta (3). Multiplicando ambos valores obtenemos la **gravedad**: 9 es crítica, 6 es alta, 3 o 4 es media y 1 o 2 es baja. No podemos vigilar todo con la misma intensidad, así que concentramos el esfuerzo en los más graves, que además son los que más han afectado a nuestros sprints.
 
**Niveles de la escala.** Probabilidad: baja (1) = no ha ocurrido o se corrigió en el mismo sprint sin repetirse; media (2) = ha ocurrido una vez; alta (3) = se ha repetido en dos o más sprints. Impacto: bajo (1) = se arregla en el mismo día; medio (2) = retrasa una historia; alto (3) = deja una historia sin cerrar en el sprint o bloquea a varias personas.
 
**Línea de corte.** Los riesgos de gravedad 9 (críticos) tienen seguimiento completo (apartado 3.0). Los de gravedad 6 tienen como mínimo un responsable y una fecha de revisión. Los de 4 o menos se revisan en la retrospectiva de cada sprint. Con esto aplicamos el criterio de Pareto: pocos riesgos concentran la mayor parte del problema.
 
**Estrategia.** Cada riesgo tiene una estrategia principal: evitar, controlar, asumir o transferir (columna "Estrategia").
 
| ID | Riesgo | Tipo | Estrategia | Probabilidad | Impacto | Gravedad |
|----|--------|------|------|--------------|---------|----------|
| R1 | Retrasos y sobrecarga del sprint | Proyecto | Controlar | Alta | Alta | 9 (Crítica) |
| R4 | Fallos en la base de datos | Técnico | Evitar | Alta | Alta | 9 (Crítica) |
| R7 | Un miembro no puede trabajar con normalidad | Proyecto | Controlar | Alta | Alta | 9 (Crítica) |
| R2 | Problemas al unir la parte visual con el servidor | Técnico | Controlar | Media | Alta | 6 (Alta) |
| R5 | Errores en el diseño de los datos | Técnico | Evitar | Media | Alta | 6 (Alta) |
| R10 | Criterios de aceptación sin cumplir | Proyecto | Controlar | Media | Alta | 6 (Alta) |
| R11 | Dependencias entre historias sin detectar | Proyecto | Evitar | Alta | Media | 6 (Alta) |
| R6 | Pocas pruebas | Técnico | Controlar | Media | Media | 4 (Media) |
| R8 | Rendimiento insuficiente | Técnico | Controlar | Media | Media | 4 (Media) |
| R9 | Errores en estados, valoraciones, reseñas y progreso | Técnico | Controlar | Media | Media | 4 (Media) |
| R12 | Errores en permisos y privacidad | Técnico | Controlar | Baja | Alta | 3 (Media) |
| R3 | Pérdida de código o conflictos al compartirlo | Proyecto | Asumir | Baja | Alta | 3 (Media) |
| R13 | Límite de almacenamiento de la base de datos compartida | Técnico | Evitar | Baja | Alta | 3 (Media) |
 
## 3. Reducción, supervisión y gestión del riesgo
 
### 3.0. Seguimiento de los riesgos críticos
 
| Riesgo | Responsable | Señal observable | Umbral | Revisión | Estado |
|---|---|---|---|---|---|
| R1 | Alba Rodríguez | Historias del sprint sin cerrar a mitad de sprint | Más de un tercio de las historias comprometidas sin empezar a mitad de sprint | Cada daily y a mitad de sprint | Activo: se ha repetido en los Sprints 1, 2 y 3 |
| R4 | Iyán Díaz | La aplicación no arranca o no guarda o consulta datos tras un cambio en el modelo de datos | Cualquier fallo | Después de cada cambio en el modelo de datos | Activo: ocurrió en los Sprints 1 y 3 |
| R7 | Beatriz de Arriba | Un miembro avisa al inicio del sprint o en un daily de que no tiene ordenador operativo | Un solo aviso | Cada daily | Activo: ocurrió en los Sprints 2 y 3 |
 
Los riesgos de gravedad 6 tienen responsable y fecha de revisión en su apartado. Los responsables son personas del equipo, repartidos entre los cinco miembros.
 
Los riesgos aparecen ordenados de mayor a menor gravedad.
 
### 3.1. R1 - Retrasos y sobrecarga del sprint
 
Es el riesgo que más se ha repetido. En el Sprint 1 no terminamos la gestión de estados, en el Sprint 2 quedaron sin hacer varias mejoras de interfaz y en el Sprint 3 las tres historias más grandes (H1.3, H1.8 y H1.10) quedaron incompletas, después de comprometernos con mucho más trabajo del que el equipo podía asumir.
 
- **Reducción.** Ajustar la carga a la capacidad real del equipo, dividir las historias grandes en partes más pequeñas que se puedan cerrar por separado, planificar el sprint entero con hitos intermedios y dar prioridad a las historias más importantes.
- **Supervisión.** En cada daily comparamos el avance con lo planificado, y a mitad de sprint hacemos una revisión más completa. Señal de alarma: más de un tercio de las historias sin empezar a mitad de sprint.
- **Gestión.** Repartir de nuevo las tareas entre los miembros y dejar para el siguiente sprint las historias menos prioritarias.
 
### 3.2. R4 - Fallos en la base de datos
 
En el Sprint 1, configurarla y conectarla con el resto de la aplicación llevó más tiempo del previsto. En el Sprint 3 volvimos a tener que ajustar cómo se guardaban los datos al añadir el progreso.
 
- **Reducción.** Probar que los datos se guardan bien cada vez que cambia su estructura, comprobar la configuración y dejar anotados los cambios.
- **Supervisión.** Tras cada cambio en el modelo de datos, la persona que lo hace comprueba que la aplicación arranca y que se pueden guardar y consultar datos, y lo anota en el canal del equipo.
- **Gestión.** Volver a la configuración anterior o trabajar temporalmente con una base de datos local con datos de prueba.
 
### 3.3. R7 - Un miembro no puede trabajar con normalidad
 
Lo hemos subido de probabilidad baja a alta. En los sprints 2 y 3 un compañero se quedó sin ordenador operativo, y su trabajo (interfaz, rendimiento y diseño) quedó sin hacer y sin reasignar.
 
- **Reducción.** Acordar de antemano una alternativa (equipo compartido, ordenadores de la universidad o un entorno en la nube), mantener la documentación al día y compartir el conocimiento técnico para que nadie sea imprescindible.
- **Supervisión.** Preguntar en cada daily si alguien tiene problemas de recursos. Si alguien avisa al inicio del sprint de que no tiene ordenador operativo, sus tareas se reasignan de inmediato.
- **Gestión.** Reasignar sus tareas desde el primer día, trabajar en pareja y, si no puede programar, darle tareas alternativas como documentación, pruebas o diseño.
 
### 3.4. R2 - Problemas al unir la parte visual con el servidor
 
Ocurrió en el Sprint 2 al conectar estados, valoraciones y reseñas, y en el Sprint 3 con el progreso, que a veces no se guardaba o no se cargaba bien. Se agravó porque cada persona trabajó por su cuenta varios días antes de juntar su parte.
 
 
**Responsable:** Paula Martínez. **Próxima revisión:** sesión de integración a mitad del siguiente sprint.
 
- **Reducción.** Acordar cómo se van a comunicar ambas partes antes de programar, probar esa comunicación con frecuencia y juntar el trabajo poco a poco durante todo el sprint.
- **Supervisión.** Sesión de integración a mitad de sprint y pruebas manuales.
- **Gestión.** Sentarse juntos quien ha hecho la parte del servidor y quien ha hecho la parte visual para encontrar y corregir el fallo.
 
### 3.5. R5 - Errores en el diseño de los datos
 
Lo hemos subido de baja a media. En el Sprint 1 vimos que el estado de una obra (por ejemplo, "visto" o "quiero ver") no podía ser único, sino distinto para cada usuario, y hubo que rehacer parte del trabajo. En el Sprint 3, el progreso y la validación de obras también obligaron a modificar el diseño.
 
 
**Responsable:** Álvaro Mota. **Próxima revisión:** planificación del siguiente sprint.
 
- **Reducción.** Revisar entre todos cómo se van a organizar los datos antes de programar, tener en cuenta que la información personal depende de la relación entre cada usuario y cada obra, y pensar en posibles ampliaciones.
- **Supervisión.** Revisar el diseño de los datos en la planificación de cada sprint.
- **Gestión.** Corregir el diseño y adaptar los datos existentes, limitando el cambio a lo afectado.
 
### 3.6. R10 - Criterios de aceptación sin cumplir
 
En el Sprint 3 detectamos tarde que faltaban criterios en las historias H1.3 y H8.1, cuando ya quedaba poco margen.
 
 
**Responsable:** Alba Rodríguez. **Próxima revisión:** daily de mitad de sprint.
 
- **Reducción.** Tener una lista de comprobación por historia con todos sus criterios.
- **Supervisión.** Revisar esos criterios en cada daily, no solo al final.
- **Gestión.** Terminar los criterios pendientes antes de empezar historias nuevas.
 
### 3.7. R11 - Dependencias entre historias sin detectar
 
Es un riesgo nuevo. Subir una obra (H1.3) necesita la validación por parte de un moderador (H8.1), que no estaba planificada, y las estadísticas (H1.10) dependen de que el registro de progreso (H1.8) esté terminado.
 
 
**Responsable:** Beatriz de Arriba. **Próxima revisión:** planificación del siguiente sprint.
 
- **Reducción.** Anotar al planificar qué historias necesita cada una y ordenar el trabajo en consecuencia.
- **Supervisión.** Revisar las dependencias a mitad de sprint.
- **Gestión.** Replanificar y hacer hueco para el trabajo no previsto.
 
### 3.8. R6 - Pocas pruebas
 
En el Sprint 2 no reservamos tiempo para pruebas y la cobertura quedó baja. En el Sprint 3 lo corregimos probando el código existente y las funcionalidades nuevas, aunque las pruebas que comprueban que todas las partes funcionan juntas siguen siendo escasas.
 
- **Reducción.** Incluir las pruebas como parte del trabajo de cada historia y no darla por terminada sin ellas.
- **Supervisión.** Comprobar que cada historia tiene pruebas antes de cerrarla.
- **Gestión.** Reservar tiempo antes de la entrega para completarlas y corregir los fallos que aparezcan.
 
### 3.9. R8 - Rendimiento insuficiente
 
En el Sprint 2 mejoramos las consultas del buscador, la optimización prevista para el Sprint 3 no se hizo en ese sprint. Se hizo en el Sprint 4, en parte (daily del 18/11: menos consultas, búsquedas limitadas a 50 resultados y carga en paralelo de la ficha), y la medición con Lighthouse sigue pendiente. Además, el catálogo crecerá con la importación automática de obras y la aplicación puede volverse lenta.
 
- **Reducción.** Optimizar las consultas, evitar las innecesarias y probar con un catálogo más grande.
- **Supervisión.** Medir cuánto tardan en cargar las búsquedas.
- **Gestión.** Revisar las consultas más lentas y mostrar los resultados por páginas.
 
### 3.10. R9 - Errores en estados, valoraciones, reseñas y progreso
 
Estas funcionalidades han dado varios problemas al relacionarse con otras partes de la aplicación y al sincronizar los datos.
 
- **Reducción.** Validar los datos que introduce el usuario y controlar los permisos para que cada persona solo pueda modificar lo suyo (H1.12 y H1.13).
- **Supervisión.** Pruebas funcionales de cada una de ellas.
- **Gestión.** Corregir los datos erróneos directamente en los registros afectados.
 
### 3.11. R12 - Errores en permisos y privacidad
 
Es un riesgo nuevo. Mantenemos la probabilidad baja porque la incidencia del Sprint 3 con los roles se corrigió en el mismo sprint y no se ha repetido; se revisará si vuelve a ocurrir. En el Sprint 3 hubo incidencias con los roles de usuario y moderador, y la plataforma maneja listas públicas y privadas (H7.5 y H5.4) y perfiles con distintos niveles de privacidad (H5.3). Un fallo podría mostrar contenido a quien no debe verlo.
 
- **Reducción.** Probar los permisos en distintas situaciones, comprobando que quien no está autorizado no accede a contenido restringido.
- **Supervisión.** Incluir pruebas de permisos en las pruebas funcionales.
- **Gestión.** Bloquear el acceso a la funcionalidad afectada hasta corregirla.
 
### 3.12. R3 - Pérdida de código o conflictos al compartirlo
 
Cuando varias personas modifican el mismo código pueden aparecer conflictos o perderse cambios. En el Sprint 2 se resolvieron sin problemas y desde entonces trabajamos mejor, por eso hemos bajado su probabilidad. Mantenemos la gravedad media porque el impacto seguiría siendo alto si se perdiera trabajo. Como medida adicional, cada miembro conserva una copia local de su código antes de integrar cambios importantes.
 
- **Reducción.** Trabajamos todos sobre la rama principal, por lo que hacemos `git pull` antes de empezar y antes de subir, subimos cambios pequeños y con frecuencia, y avisamos cuando se va a tocar un archivo compartido.
- **Supervisión.** En los daily preguntamos si alguien ha tenido conflictos o ha tocado archivos compartidos.
- **Gestión.** Recuperar la última versión estable del repositorio y resolver los conflictos entre dos personas.


### 3.13. R13 - Límite de almacenamiento de la base de datos compartida

Toda la aplicación usa una única base de datos compartida cuyo espacio es limitado. Si se llenara, la aplicación dejaría de guardar valoraciones, reseñas, listas y estados de todo el equipo a la vez. Aún no ha ocurrido (probabilidad baja), pero su impacto sería alto, y por eso lo evitamos desde el diseño en lugar de esperar a que pase. El riesgo se hizo más importante al integrar las APIs externas (TMDB, Google Books y RAWG), porque copiar su catálogo entero habría llenado el espacio en poco tiempo.

- **Reducción.** De las obras que vienen de una API se guarda solo una referencia mínima (la API de origen, su identificador, el tipo, el título, el idioma y los géneros), lo imprescindible para que las valoraciones, reseñas, listas y estados de las personas puedan apuntar a la obra. El resto de los datos y las portadas no se copian: se obtienen de la API cuando se muestra la obra, y las portadas de las obras subidas a mano se guardan como una dirección (URL) y no como imagen. Las fotos de perfil se guardan en un servicio externo de imágenes, no en la base de datos. Además, las búsquedas repetidas se atienden desde una caché y no se guardan.
- **Supervisión.** Al cambiar el modelo de datos o añadir una integración nueva, se revisa qué datos nuevos se guardan y si se pueden pedir a la API en lugar de copiarlos. Se vigila el uso de espacio de la base de datos en el panel del proveedor al cerrar cada sprint.
- **Gestión.** Si el espacio se acercara al límite, borrar los datos de prueba y las referencias de obras que nadie ha usado, y reducir lo que se guarda de cada obra.
 
## 4. Planificación temporal
 
La supervisión es continua:
 
- **En cada daily:** repasamos los riesgos más graves (R1, R4, R7 y R10).
- **A mitad de sprint:** hacemos una sesión de integración y revisamos las dependencias entre historias y los criterios de aceptación.
- **Al cerrar el sprint:** en la review y la retrospectiva volvemos a valorar la probabilidad y el impacto de cada riesgo.
 
## 5. Resumen
 
Los riesgos que más han afectado al proyecto son la sobrecarga de los sprints, los problemas con la base de datos y la falta de disponibilidad de algún miembro. Las medidas que más nos ayudarán son dividir las historias grandes, juntar el trabajo pronto y tener acordado un plan para cuando alguien no pueda trabajar.
 
## 6. Registro de cambios
 
Historial completo de este documento, reconstruido a partir de las versiones de la página.
 
| Fecha | Autor/a | Cambio |
|---|---|---|
| 20/10/2026 | Alba Rodríguez | Primera versión: tabla de 10 riesgos (R1 a R10) con probabilidad, impacto, medidas preventivas y plan de contingencia. Escrita en el Sprint 2. |
| 16/11/2026 | Álvaro Mota | **Reescritura completa tras los tres primeros sprints**, con la estructura de un plan de Reducción, Supervisión y Gestión del Riesgo (RSGR): introducción, priorización, plan por riesgo (reducción, supervisión, gestión), planificación temporal y resumen. Los riesgos se renombran en lenguaje más claro y se clasifican en riesgos «del proyecto» y «técnicos» (no se consideran los de negocio). Se añaden dos riesgos nuevos que habían aparecido en los sprints: **R11** (dependencias entre historias sin detectar) y **R12** (errores en permisos y privacidad). La gravedad pasa a calcularse como probabilidad × impacto (escala 1 a 3). Se actualizan las valoraciones con lo ocurrido: **suben** R1 (retrasos y sobrecarga), R5, R7 (miembro sin poder trabajar con normalidad), R8 y R10 y **baja** R3 (pérdida de código); R1, R4 y R7 quedan como críticos (gravedad 9). Se anota lo vivido en cada sprint (sobrecarga de los Sprints 1 a 3, fallos de la base de datos de los Sprints 1 y 3, el miembro sin portátil de los Sprints 2 y 3, criterios que faltaban en H1.3, H1.8 y H8.1) y los riesgos se ordenan de mayor a menor gravedad. |
| 10/12/2026 | Álvaro Mota | Respuesta a las revisiones técnicas (RTF). Se definen los **niveles de la escala** de probabilidad e impacto y la **línea de corte** (qué riesgos reciben seguimiento completo y cuáles solo revisión en la retrospectiva). Se añade la **estrategia** de cada riesgo (evitar, controlar, asumir o transferir) y la nueva sección 3.0 de **seguimiento de los riesgos críticos** (R1, R4 y R7) con responsable, señal observable, umbral, fecha de revisión y estado. Se asignan **responsables y fecha de revisión** a los riesgos de gravedad 6 (R2, R5, R10 y R11) y se añaden señales de alarma a las medidas de supervisión. Se actualizan R8 (rendimiento: lo hecho en el Sprint 4, con menos consultas y resultados limitados a 50) y R10 (criterios que faltaban en H1.3 y H8.1) con lo ocurrido en el Sprint 4, y se reescriben las medidas de R3 para reflejar que el equipo trabaja sobre la rama principal. |
| 13/12/2026 | Álvaro Mota | **Error:** el contenido de esta página se sustituyó por una copia del texto de la planificación del Sprint 5 al pegar el texto en la página equivocada. Durante tres días el documento de riesgos no estuvo disponible en la Wiki. |
| 16/12/2026 | Iyán Díaz | Se restaura el documento de riesgos tal como estaba el 10/12/2026 y se completa este registro de cambios. |
| 16/12/2026 | Paula Martínez | Se añade el riesgo R13 (límite de almacenamiento de la base de datos compartida) y su plan. Documenta una decisión que el equipo ya había aplicado al programar las integraciones con las APIs: guardar solo una referencia mínima de las obras externas y no copiar sus portadas. |
 