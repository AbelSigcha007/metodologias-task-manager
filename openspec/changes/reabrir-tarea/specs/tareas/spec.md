## ADDED Requirements

### Requirement: Reabrir una tarea completada
La API SHALL permitir reabrir una tarea mediante PUT /tasks/{task_id}/reopen.

#### Scenario: Reabrir una tarea completada
- **WHEN** se reabre una tarea con completed true
- **THEN** la API devuelve HTTP 200 y completed false

#### Scenario: Reabrir una tarea ya pendiente
- **WHEN** se reabre una tarea con completed false
- **THEN** la API devuelve HTTP 200, conserva completed false e incluye el mensaje "La tarea ya está pendiente"

#### Scenario: Tarea inexistente
- **WHEN** el ID no existe
- **THEN** la API devuelve HTTP 404 con el mensaje "Tarea no encontrada"
