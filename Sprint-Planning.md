# Sprint 1

## Objetivo principal del sprint
Implementar las funcionalidades mínimas para que un usuario pueda **buscar obras y cambiar su estado**, construyendo el núcleo inicial de la plataforma. 

Este sprint se centra en la interacción básica del usuario con el contenido, **sin necesidad de registro**, para así acelerar el desarrollo inicial. 

## Historias de usuario que se van a comenzar a realizar
* Historia 2.2: Buscador unificado 
* Historia 1.2: Ficha técnica (versión mínima): No se construye toda la ficha con todos los datos, únicamente los estrictamente necesarios. Por ejemplo, en el caso de los libros solo contendrán el título y el autor, para poder seleccionarlos. 
* Historia 1.1: Estado de la obra.

## Tareas para realizar el sprint 
### Historia 2.2: Buscador unificado
* Endpoint /search
* Sin filtros por tipo aún 
* Vista de resultados

### Historia 1.2: Ficha técnica
* Endpoint /work/{id}
* Mostrar título, autor, tipo
* Mostrar estado actual 

### Historia 1.1: Estado de obra 
* Crear enum de estados 
* Botones de estado 
* Guardado temporal (en una variable)

## Requisitos para dar por finalizado el sprint 
1. La funcionalidad es visible y usable en el frontend.
2. No existen errores críticos.
3. La documentación en la Wiki está actualizada.

## Entregables
1. Buscador funcional
2. Ficha técnica mínima 
3. Estado de obra básico
