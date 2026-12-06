## Why
Permitir dar seguimiento a trabajo adicional en una tarea que se había dado por terminada.

## What Changes
- Se agrega la operación PUT /tasks/{task_id}/reopen.
- Fuera de alcance: cambiar el título, borrar tareas, guardar historial, base de datos y control de acceso.

## Impact
- Código afectado: main.py (una función nueva).
- Las operaciones existentes no cambian.
