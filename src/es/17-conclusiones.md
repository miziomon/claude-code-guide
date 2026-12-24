# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) | [Índice](README.md) | [Epílogo](epilogo.md) →

---

## 17. Conclusiones: por qué la CLI y no solo el chat

Queda una pregunta legítima: *¿por qué usar Claude Code CLI cuando puedo pegar el código en un chat del navegador?*

El chat va muy bien, y en algunos casos es la mejor opción. Las diferencias que cuentan son tres.

### 17.1 Contexto persistente: dejar de presentarse cada vez

En un chat nuevo, sin más preparación, Claude no sabe nada de tu proyecto: convenciones de nombres, stack, reglas inquebrantables, comandos de build. Tienes que volver a explicarlo todo, o esperar que lo adivine a partir del código que pegas.

Con la CLI escribes estas cosas una vez en el **`CLAUDE.md`**, y Claude Code lo lee en cada sesión. Cuando el proyecto cambia, `/init` te propone cómo actualizarlo. Con `--continue` y `--resume` retomas una conversación interrumpida días antes. Auto Memory conserva lo que Claude aprende sobre el proyecto ([sección 7.7](07-memoria.md#77-auto-memory-qué-es-y-qué-cambia)). Las sesiones en la nube continúan incluso con el portátil cerrado ([sección 15.13](15-workflows-avanzados.md#1513-más-allá-del-terminal-sesiones-paralelas-programadas-y-remotas)).

Es la misma lógica de `.editorconfig`, `.eslintrc` y `.gitignore`: las reglas están en un archivo del proyecto, no en tu cabeza.

### 17.2 Autonomía agéntica: ejecuta, no solo sugiere

En el chat Claude produce texto y tú haces de puente. Copias el código en el editor, guardas, ejecutas el test, lees el error, lo pegas en el chat, esperas la corrección y vuelves a empezar.

En la CLI Claude trabaja **dentro del terminal**: lee los archivos, ejecuta los comandos, ve los errores, hace commits, abre PR, consulta bases de datos vía MCP. El ciclo «escribe, prueba, corrige» cabe entero en una conversación:

```
Tú:      "El test auth/login.test.js falla. Averigua por qué y corrígelo."

Claude:  [lee el test]
         [lee el código bajo test]
         [ejecuta npm test -- auth/login.test.js]
         [analiza la salida]
         [identifica el bug]
         [modifica el código]
         [vuelve a ejecutar el test]
         [todo en verde]
         "Corregido. El problema estaba en la gestión del token expiry.
          He modificado validateToken() en las líneas 34-38."
```

Esta autonomía tiene riesgos: por eso el libro dedica capítulos enteros a la seguridad y a Plan Mode. Pero si la gestionas bien, abordas también trabajos que en el chat ni siquiera empezarías, porque coordinarlos a mano cuesta demasiado.

### 17.3 Integración en el workflow real

El desarrollo profesional incluye también git, tests, linting, CI/CD, code review, dependencias y entornos. El chat se queda fuera de todo esto; la CLI trabaja dentro.

**Git nativo.** Claude Code hace commits, abre ramas, resuelve conflictos de merge, escribe mensajes de commit en Conventional Commits y gestiona el stash. No tienes que explicarle el diff: lo lee de `git diff`.

**Tests y lint en bucle.** Ejecuta la suite de tests, lee los errores del linter y reintenta hasta que pasa. Tú no copias nada de una ventana a otra.

**CI/CD headless.** Con el flag `-p` Claude se convierte en un comando de pipeline, que se combina con los demás mediante pipes:

```bash
gh pr diff 142 | claude -p "Haz una security review de este diff: \
  enumera los problemas por orden de gravedad" > review-pr-142.md
```

Pon un paso así en un workflow de GitHub Actions y tienes una code review automática en cada push. La variante con `--output-format json`, que los pasos siguientes pueden leer, está en la [sección 15.7](15-workflows-avanzados.md#157-modo-headless-para-cicd).

Si el repositorio está en GitHub existe también la acción oficial `anthropics/claude-code-action@v1`, que configuras con `/install-github-app`. Lleva a Claude a las issues y las pull requests: basta con mencionar `@claude` en un comentario.

### 17.4 Cuándo el chat sigue siendo la opción correcta

En estos casos conviene abrir claude.ai:

- **Brainstorming conceptual** sin código concreto: «¿Qué patrones puedo usar para implementar un sistema de feature flags?»
- **Aprendizaje de un framework nuevo**: necesitas una explicación, no la ejecución
- **Preguntas de arquitectura abstractas**: «¿Vale la pena introducir CQRS en este contexto?»
- **Revisión de snippets sueltos** de código que no tienes en local: pegas la función y hablas de ella
- **Temas ajenos al código**: escritura, análisis de documentos, planificación

En diciembre de 2026 la frontera ya no pasa entre terminal y navegador. Claude Code se ejecuta también en el navegador (Claude Code on the web, con sesiones en la nube), en la app móvil y en la app de escritorio. Con Remote Control sigues y diriges desde el teléfono una sesión local ([sección 15.13](15-workflows-avanzados.md#1513-más-allá-del-terminal-sesiones-paralelas-programadas-y-remotas)). La verdadera distinción es entre un asistente que conversa y un agente que trabaja sobre tu código con tus herramientas.

La regla práctica: si la respuesta que buscas es código que integrar en el proyecto, usa la CLI. Si es una idea, un principio o una explicación, basta el chat.

### 17.5 Por dónde empezar

Si estás empezando, instala Claude Code y pruébalo en un proyecto pequeño y no crítico. Escribe un `CLAUDE.md` decente y usa Plan Mode para las tareas no triviales. Los dos primeros días son los más duros; luego resulta más fácil. Al cabo de una semana decide si es para ti.

---

> ← [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) | [Índice](README.md) | [Epílogo](epilogo.md) →
