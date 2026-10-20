## Gestión de Riesgos

| ID | Riesgo | Probabilidad | Impacto | Medidas Preventivas | Plan de Contingencia |
|----|---------|--------------|----------|---------------------|----------------------|
| R1 | Retrasos en el desarrollo de funcionalidades asignadas | Media | Alta | Planificación detallada del sprint y seguimiento continuo | Reasignar tareas entre los miembros del equipo |
| R2 | Problemas de integración entre frontend y backend | Media | Alta | Definir claramente los endpoints y probar la API periódicamente | Realizar sesiones de integración y corrección conjunta |
| R3 | Pérdida de código o conflictos en Git | Media | Alta | Uso correcto de ramas, commits frecuentes y repositorio remoto | Restaurar versiones estables desde GitHub |
| R4 | Fallos en la conexión con PostgreSQL | Alta | Alta | Validar la configuración y realizar pruebas tempranas de persistencia | Restaurar configuración previa o utilizar una base de datos temporal |
| R5 | Errores en el modelo de datos | Baja | Alta | Revisar el diseño de entidades antes de implementarlas | Realizar migraciones y correcciones de la base de datos |
| R6 | Baja cobertura de pruebas | Media | Media | Desarrollar casos de prueba para funcionalidades críticas | Corregir incidencias detectadas antes de la entrega |
| R7 | Ausencia temporal de algún miembro del equipo | Baja | Alta | Compartir documentación y avances de forma continua | Redistribuir las tareas pendientes |
| R8 | Rendimiento insuficiente en las búsquedas | Baja | Media | Optimizar consultas y utilizar índices en PostgreSQL | Revisar y mejorar las consultas más costosas |
| R9 | Errores en la gestión de estados, valoraciones o reseñas | Media | Media | Validar datos y controlar permisos de acceso | Corregir inconsistencias detectadas en los registros |
| R10 | Incumplimiento de requisitos funcionales | Baja | Alta | Revisiones periódicas de los requisitos del proyecto | Priorizar la implementación de requisitos obligatorios |