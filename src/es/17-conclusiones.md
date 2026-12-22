# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) | [Índice](README.md) | [Epílogo](epilogo.md) →

---

## 17. Conclusiones: por qué la CLI y no solo el chat

Después de haber abordado instalación, comandos, Plan Mode, CLAUDE.md, Skills y todo lo demás, queda una pregunta legítima que vale la pena explicitar: *¿por qué usar Claude Code CLI cuando puedo simplemente pegar el código en un chat del navegador?*

El chat sigue siendo una herramienta muy válida, y de hecho en algunos escenarios es la opción más eficaz, pero tres diferencias hacen de la CLI una herramienta cualitativamente distinta, no una simple variante del canal.

### 17.1 Contexto persistente: dejar de presentarse cada vez

En el chat tradicional cada nueva sesión parte de cero y el modelo no sabe nada de tu proyecto: las convenciones de nombres, el stack, las reglas inquebrantables, los comandos de build. Cada vez tienes que volver a explicarlo todo, o confiar en que Claude lo adivine a partir del código que pegas.

Con la CLI, **`CLAUDE.md` es un contrato permanente**: se lee automáticamente en cada sesión, es jerárquico (global de usuario, monorepo, proyecto) y puedes regenerarlo con `/init` cada vez que el proyecto evoluciona, mientras que los comandos `--continue` y `--resume` te permiten retomar conversaciones interrumpidas días antes en el mismo estado de contexto. A esto se añaden la Auto Memory, que conserva de una sesión a otra lo que Claude aprende sobre el proyecto ([sección 7.7](07-memoria.md#77-auto-memory-qué-es-y-qué-cambia)), y las sesiones en la nube, que continúan incluso con el portátil cerrado ([sección 15.13](15-workflows-avanzados.md#1513-más-allá-del-terminal-sesiones-paralelas-programadas-y-remotas)).

Esto cambia la forma en que piensas tu entorno de desarrollo: en lugar de reconfigurar mentalmente la IA en cada apertura, configuras una vez y trabajas, con la misma lógica de los archivos `.editorconfig`, `.eslintrc` y `.gitignore`, que consolidan las reglas del proyecto de una vez por todas.

### 17.2 Autonomía agéntica: ejecuta, no solo sugiere

En el chat Claude produce texto y tú eres el puente humano: copias el código en el editor, guardas, abres el terminal, ejecutas el test, lees el error, vuelves al chat, pegas el error, esperas la corrección, copias la corrección, la pegas en el editor, y así sucesivamente; cada paso es una interrupción del flujo.

En la CLI, Claude **es** el terminal: lee los archivos, ejecuta los comandos, ve los errores, hace commits, abre PR, consulta bases de datos vía MCP, navega por los directorios, lanza tests. El ciclo «escribe → prueba → corrige» se convierte así en una conversación continua que nunca requiere salir de la herramienta:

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

Esta autonomía tiene su reverso, y es el motivo por el que hay capítulos enteros sobre seguridad y sobre Plan Mode, pero cuando está bien gestionada multiplica la productividad de forma no lineal: no haces una cosa más rápido, haces cosas que en el chat simplemente no harías porque el coste de orquestación manual es demasiado alto.

### 17.3 Integración en el workflow real

El desarrollo profesional no es solo escribir código: es git, test suite, linting, CI/CD, code review, dependencias, entornos. El chat vive **junto a** este workflow; la CLI vive **dentro**.

**Git nativo.** Claude Code hace commits, abre ramas, resuelve conflictos de merge, escribe mensajes de commit en Conventional Commits y gestiona el stash; no eres tú quien le explica el diff, porque lo lee directamente de `git diff`.

**Tests y lint en bucle.** La CLI ejecuta la test suite, lee los errores del linter y reintenta hasta que pasa, sin copiar y pegar entre ventanas y sin «espera que te mando la salida».

**CI/CD headless.** El flag `-p` convierte a Claude en una herramienta de pipeline, componible con cualquier otro comando mediante pipe:

```bash
gh pr diff 142 | claude -p "Haz una security review de este diff: \
  enumera los problemas por orden de gravedad" > review-pr-142.md
```

Inserta un paso así en un workflow de GitHub Actions (la variante con `--output-format json`, parseable por los pasos siguientes, está en la [sección 15.7](15-workflows-avanzados.md#157-modo-headless-para-cicd)) y tienes code review con IA automática en cada push; intenta conseguir lo mismo con un chat en el navegador. Si el repositorio está en GitHub, la acción oficial `anthropics/claude-code-action@v1`, configurable con `/install-github-app`, lleva el mismo mecanismo directamente a issues y pull requests: basta con mencionar `@claude` en un comentario.

### 17.4 Cuándo el chat sigue siendo la opción correcta

Por honestidad, conviene reconocer que hay casos en los que abrir claude.ai es la mejor jugada:

- **Brainstorming conceptual** sin código concreto: «¿Qué patrones puedo usar para implementar un sistema de feature flags?»
- **Aprendizaje de un framework nuevo**: necesitas pedagogía, no ejecución
- **Preguntas de arquitectura abstractas**: «¿Vale la pena introducir CQRS en este contexto?»
- **Revisión de snippets sueltos** de código que no tienes en local: pegas la función en el chat y discutes el detalle, sin necesidad de que un agente vea el repositorio entero
- **Conversaciones con Claude sobre temas ajenos al código**: escritura, análisis de documentos, planificación

Además, en otoño de 2026 la frontera ya no pasa entre terminal y navegador: Claude Code también se ejecuta en el navegador (Claude Code on the web, con sesiones en la nube), en la app móvil, en la app de escritorio, y con Remote Control una sesión local se sigue y se dirige desde el teléfono ([sección 15.13](15-workflows-avanzados.md#1513-más-allá-del-terminal-sesiones-paralelas-programadas-y-remotas)). La distinción que cuenta es entre un asistente que conversa y un agente que trabaja sobre tu código con tus herramientas, sea cual sea la ventana desde la que lo observes.

La regla práctica: si la respuesta es **«código que integrar en mi proyecto»**, usa la CLI. Si la respuesta es **«una idea, un principio, una explicación»**, el chat basta.

### 17.5 En resumen

Claude Code CLI no es «Claude en el chat con otra interfaz», sino una herramienta agéntica que transforma un asistente lingüístico en un **compañero junior operativo**: puede hacer cosas, no solo aconsejarlas. Para quien desarrolla profesionalmente, la diferencia es la misma que hay entre tener un consultor que manda correos y tener un becario en la mesa de al lado: ambos útiles, pero en contextos distintos.

Mi consejo, si estás empezando: instala Claude Code, prueba con un proyecto pequeño y no crítico, escribe un `CLAUDE.md` decente, usa siempre Plan Mode para las tareas no triviales y después de una semana evalúa: la curva es empinada los dos primeros días, luego se allana.

---

> ← [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) | [Índice](README.md) | [Epílogo](epilogo.md) →
