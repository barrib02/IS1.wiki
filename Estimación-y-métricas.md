# Estimación y métricas

Esta página reúne cómo estimamos, qué hemos conseguido en cada sprint y qué medimos. Los valores marcados como **[pendiente]** los debe confirmar el equipo.

## 1. Escala de tamaño

Cada historia tiene un tamaño en su ficha del [Backlog](Backlog). Para poder planificar con la capacidad real, cada tamaño equivale a un esfuerzo en horas de trabajo del equipo (valores propuestos, a confirmar por el equipo):

| Tamaño | Horas (propuesta) |
|---|---|
| Muy pequeño | 1-3 h |
| Pequeño | 4-8 h |
| Mediano | 9-16 h |
| Grande | 17-30 h |
| Muy grande | más de 30 h (se divide antes de planificarla) |

## 2. Velocidad por sprint

| Sprint | Historias cerradas | Observaciones |
|---|---|---|
| Sprint 1 | 2 (H2.2, H1.2) | Mucho trabajo de configuración de la base de datos |
| Sprint 2 | 4 (H1.1, H1.4, H1.5, H2.2) | Mejoras avanzadas de interfaz sin hacer |
| Sprint 3 | 7 (H2.6, H7.5, H3.1, H3.2, H4.2, H4.4, H4.5) | H1.3, H1.8, H8.1 y H1.10 quedaron parciales o sin hacer |
| Sprint 4 | 14 | Incluye H2.4 y H3.3, previstas solo como avanzadas |
| Sprint 5 | [pendiente] | Se rellena en la review |

La velocidad se mide en número de historias cerradas. Cuando la escala de horas esté confirmada, se añadirá también en horas.

## 3. Alcance mínimo (MVP)

El producto mínimo está formado por las historias de prioridad alta del [Backlog](Backlog): registro e inicio de sesión, estado de las obras, ficha técnica, valoraciones, reseñas y buscador.

## 4. Recursos

Equipo de cinco personas. Herramientas: GitHub, Eclipse, PostgreSQL en Neon, y las APIs TMDB, Google Books y RAWG. Riesgo asociado: R7 en [Gestión de riesgos](Gesti%C3%B3n-de-riesgos).

## 5. Métricas mínimas

| Métrica | Cómo se mide | Objetivo |
|---|---|---|
| Historias cerradas por sprint | Review de cada sprint | Cerrar todas las comprometidas |
| Historias comprometidas y no cerradas | Review | 0 al final del proyecto |
| Días de daily registrados | Daily Scrum | Un daily por cada día de trabajo |
| Riesgos críticos con responsable | Gestión de riesgos | 3 de 3 |

## 6. Reflexión sobre las estimaciones

Estimamos con tamaños relativos y sin horas, por lo que nos comprometimos con más trabajo del que podíamos asumir (Sprint 3). Con lo que sabemos ahora, estimaríamos en horas, usaríamos la velocidad real y dividiríamos las historias grandes antes de planificarlas.
