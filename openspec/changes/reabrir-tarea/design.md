## Context
API de tareas de la semana 9 en Python y FastAPI. Las tareas se guardan en la lista tasks en memoria. Todo está en main.py.

## Decisions
- Ruta: PUT /tasks/{task_id}/reopen, paralela a /complete.
- Archivo y función: main.py, nueva función reopen_task(task_id).
- Si la tarea está completada: se cambia completed a false y se devuelve la tarea.
- Si ya está pendiente: se conserva el estado y se devuelve la tarea con el campo message "La tarea ya está pendiente" (HTTP 200).
- Si el ID no existe: HTTP 404 con "Tarea no encontrada", igual que complete_task.
- Se conserva el almacenamiento en memoria y las operaciones actuales.

## Verification
- Escenario 1: crear tarea, completarla, reabrirla. Esperado: 200 y completed false.
- Escenario 2: reabrir la misma tarea otra vez. Esperado: 200, completed false y mensaje.
- Adicional: reabrir el ID 999. Esperado: 404.

## Arquitectura
- Una sola aplicación FastAPI ejecutada con Uvicorn (monolito, un proceso).
- Swagger UI (/docs) envía la solicitud PUT; main.py aplica la regla; la lista tasks en memoria guarda el estado.
- Tecnologías: Python (lenguaje), FastAPI (framework), Swagger UI (interfaz de prueba).

## Atributos de calidad
- Mantenibilidad: la regla de reapertura vive solo en reopen_task. Resultado esperado: ajustar la regla cambiando una sola función, sin tocar otras rutas.
- Confiabilidad: una solicitud con ID inexistente devuelve 404 y no altera la lista. Se comprueba con GET /tasks después del error.

## Decisiones por principio
- SRP y alta cohesión: la regla se aplica en reopen_task (main.py), junto a complete_task, porque ambas gestionan el estado de una tarea.
- Bajo acoplamiento: la regla se comprueba llamando a la API, sin depender de ninguna pantalla.
- DRY: la regla queda escrita una sola vez en reopen_task. El recorrido de la lista y el 404 repiten el patrón de complete_task; si una tercera operación lo necesita, se extrae una función compartida.
- KISS: cambio mínimo, una ruta PUT y un cambio de estado en la lista; sin parámetros ni modelos nuevos.

## Aprobación del diseño
- Revisó: Bryan Abel Sigcha Ante
- Decisión: Aprobado
- Motivo: conserva Python, FastAPI y las operaciones de la semana 9, y explica cómo verificar los dos escenarios y el 404.
