# AGENTS.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Idioma

**Escribe todo el contenido del proyecto en español neutro.**

- Usa tuteo: "abre", "ejecuta", "tienes", "puedes".
- Evita el voseo: "abrí", "ejecutá", "tenés", "podés".
- Evita regionalismos: "acá" → "aquí", "celular" → "teléfono", "notebook" → "laptop".
- Aplica la regla a READMEs, comentarios, mensajes de tests, textos de interfaz y mensajes de error.
- No cambies identificadores de código (variables, funciones, archivos) solo por el idioma.

## 6. Memoria entre sesiones

La memoria del agente vive en `.opencode/memoria/`: un índice en `mem.md` y una
memoria de detalle por tarea en `tareas/`. El índice se carga automáticamente
en cada sesión mediante `instructions`.

- Revisa el índice de `mem.md` al comenzar una tarea no trivial.
- Abre solo las memorias de detalle relacionadas por tema, componente, archivos
  o referencias del usuario. Si no hay coincidencia, busca en títulos y
  resúmenes antes de abrir archivos completos.
- Al completar una tarea o hito relevante, actualiza o crea su archivo de
  detalle y añade una entrada breve en el índice de `mem.md`.
- No registres tareas triviales, conversaciones completas, registros extensos
  ni contenido recuperable del código o de Git.
- Nunca guardes credenciales ni secretos.
- Si la memoria contradice el código, el código es la fuente actual: verifica y
  corrige la memoria.
- Depura entradas obsoletas al actualizar para mantener el índice compacto.
- Guarda las fechas como `AAAA-MM-DD` y nombra los archivos como
  `tareas/AAAA-MM-DD-slug.md`.
- Formato de cada detalle: título, `Última actualización`, `Estado`, `Objetivo`,
  `Decisiones y motivos`, `Cambios relevantes`, `Archivos relacionados`,
  `Pendientes`, `Cómo verificar`.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
