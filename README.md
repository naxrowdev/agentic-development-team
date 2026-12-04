# agentic-development-team

Proyecto con guías de comportamiento para agentes de código y un sistema de
memoria local entre sesiones de OpenCode.

## Contenido

- `AGENTS.md`: guías de comportamiento para agentes de código (pensar antes de
  programar, cambios mínimos, verificación orientada a objetivos, español
  neutro).
- `.opencode/memoria/`: memoria local del agente entre sesiones. `mem.md` es el
  índice y `tareas/` guarda un detalle por tarea. No se comparte mediante Git.
- `.opencode/opencode.jsonc`: configura la carga automática del índice de
  memoria en cada sesión.

## Sistema de memoria

- El índice `mem.md` se carga automáticamente en cada sesión de OpenCode.
- Los archivos de detalle se leen solo cuando la tarea actual los requiere.
- Al completar una tarea o hito relevante, el agente crea o actualiza su
  memoria de detalle y mantiene el índice compacto.
