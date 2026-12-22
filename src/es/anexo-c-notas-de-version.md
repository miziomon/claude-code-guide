# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Anexo B — Fuentes](anexo-b-fuentes.md) | [Índice](README.md) | [Anexo D — Cronología de los modelos](anexo-d-modelos.md) →

---

## Anexo C — Notas de la versión

Claude Code evoluciona a un ritmo intenso, con lanzamientos casi diarios de la serie 2.x. Esta ficha no sustituye al [changelog oficial](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), que sigue siendo la fuente autorizada y siempre actualizada: sirve para fijar las etapas principales y para vincular las funcionalidades citadas en el libro con la versión en la que aparecieron. Por decisión editorial, la única fuente de los números de versión citados en este libro es el CHANGELOG oficial: cuando la documentación indica una versión distinta prevalece el CHANGELOG, y las funciones que no figuran en él con una entrada propia se describen sin número. Por tanto, los números de versión de los lanzamientos recientes son fiables; las fechas exactas de cada versión menor deben comprobarse en el changelog, mientras que para los hitos más antiguos indico las fechas de los anuncios oficiales y no los números de versión, que para ese periodo no están documentados de forma estable.

**Los hitos fundacionales (2024-2025).** Claude Code nace como proyecto interno de Anthropic en 2024 y llega como *limited research preview* el 24 de febrero de 2025. A lo largo de 2025 se añaden los pilares que hoy damos por sentados: Plan Mode, el protocolo MCP, los Hooks. La *general availability* llega el 22 de mayo de 2025, el marketplace de plugins entra en beta pública el 9 de octubre de 2025, y en los meses siguientes se consolidan las skills como mecanismo principal de extensión y la Auto Memory. La cronología detallada de los modelos que corren dentro de la CLI, de Opus 4.5 a Haiku 5.5, está en el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos).

**Los lanzamientos recientes de la serie 2.1 (2026).** La tabla recoge las versiones en las que aparecieron las funcionalidades citadas en el libro. Las fechas de los lanzamientos ligados a los modelos coinciden con las de las fichas del [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos), de Opus 4.6 (5 de febrero de 2026) a Haiku 5.5 (7 de octubre de 2026); el resto se sitúa entre febrero y octubre de 2026.

| Versión | Novedad principal |
|-----|--------------------|
| v2.1.32 | Opus 4.6 (Anexo D); Agent Teams en research preview (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, sección 12.7); Auto Memory: Claude registra y recupera memorias por sí mismo (capítulo 7); «Summarize from here» en el selector de mensajes |
| v2.1.45 | Soporte de Sonnet 4.6 (Anexo D) |
| v2.1.59 | Auto Memory pasa a llamarse auto-memory y se gestiona con `/memory` (capítulo 7) |
| v2.1.63 | Hooks de tipo `http`, que envían el JSON del evento a una URL (capítulo 13) |
| v2.1.86 | Primera mención en el changelog del auto mode, el permission mode basado en un clasificador (sección 9.5); la versión de debut no está documentada |
| v2.1.92 | Eliminado `/vim`: el modo Vim se activa desde `/config` (sección 4.7) |
| v2.1.108 | `/recap` para el resumen de la sesión; `/undo` pasa a ser un alias de `/rewind` (secciones 4.5 y 8.5) |
| v2.1.111 | Opus 4.7 con el nivel de effort `xhigh`; auto mode para los suscriptores Max, ya sin el flag `--enable-auto-mode`; `/ultrareview`; herramienta PowerShell en despliegue en Windows (sección 9.5, Anexo D) |
| v2.1.117 | En los builds nativos para macOS y Linux las herramientas `Glob` y `Grep` dejan paso a `bfs` y `ugrep` vía Bash (sección 5.3) |
| v2.1.120 | En Windows Git for Windows ya no es obligatorio: en su ausencia la shell es PowerShell (sección 2.4) |
| v2.1.139 | `/goal`: condición de finalización comprobada en cada turno (sección 15.12) |
| v2.1.143 | Un Stop hook que bloquea sin parar cierra el turno tras 8 bloqueos consecutivos (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`, sección 13.8) |
| v2.1.147 | `/code-review`: revisión del diff en busca de bugs de corrección (sección 4.5) |
| v2.1.152 | `/reload-skills`: recarga las skills sin reiniciar la sesión (sección 4.6); evento de hook `MessageDisplay` (sección 13.3) |
| v2.1.153 | `/model` guarda la elección como predeterminada para las sesiones siguientes (sección 4.5) |
| v2.1.154 | Opus 4.8, workflows dinámicos, fast mode en Opus 4.8, sesiones en segundo plano, lean system prompt |
| v2.1.160 | La palabra clave de los workflows pasa a ser `ultracode` (era `workflow`; sección 15.11) |
| v2.1.169 | `/cd` (cambio de directorio sin invalidar la caché) y `--safe-mode` (sección 13.7) |
| v2.1.170 | Soporte de Claude Fable 5, la clase por encima de Opus (Anexo D) |
| v2.1.172 | Los subagents pueden lanzar subagents propios, hasta cinco niveles (revisado después, véanse la v2.1.217 y la v2.1.219) |
| v2.1.178 | Agent Teams con un equipo implícito por sesión (eliminados `TeamCreate` y `TeamDelete`); reglas de permiso sobre los parámetros de las herramientas, como `Agent(model:opus)` (secciones 12.7 y 12.8) |
| v2.1.181 | El límite de cinco niveles vale también para los subagents en primer plano |
| v2.1.186 | Los subagents en segundo plano llevan las solicitudes de permiso a la sesión principal en lugar de denegarlas por su cuenta (sección 12.7); Claude responde por sí mismo a la salida de los comandos `!` (sección 4.8) |
| v2.1.197 | Soporte de Claude Sonnet 5, que pasa a ser el modelo por defecto |
| v2.1.198 | Los subagents corren en segundo plano por defecto; eliminado el asistente de `/agents`; el subagent Explore hereda el modelo de la sesión principal (con tope en Opus) en lugar de correr en Haiku |
| v2.1.200 | El permission mode `default` pasa a llamarse *Manual* (se acepta también `manual`) |
| v2.1.202 | Entrada Dynamic workflow size en `/config`, una guideline sobre el tamaño de los workflows dinámicos (sección 15.11) |
| v2.1.205 | `/doctor` se convierte en un chequeo completo que diagnostica y corrige los problemas (alias `/checkup`) |
| v2.1.210 | El clasificador del auto mode usa Sonnet 5 por defecto en las sesiones externas; en Bedrock, Vertex y Foundry el auto mode ya no requiere opt-in (sección 9.5, Anexo D) |
| v2.1.212 | `/fork` copia la conversación en una nueva sesión en segundo plano; el comportamiento antiguo pasa a `/subtask` (sección 4.5) |
| v2.1.217 | Tope de subagents en ejecución simultánea (20 por defecto, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) y anidamiento desactivado por defecto (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`) |
| v2.1.218 | Los hooks del frontmatter de un agent corren solo si su carpeta ha aceptado el workspace trust |
| v2.1.219 | Soporte de Claude Opus 5, nuevo modelo `opus` por defecto; fast mode en Opus 5; subagents anidados reactivados con una profundidad por defecto de 3 |
| v2.1.222 | Eliminado `/ultraplan` |
| v2.1.223 | `/review` pasa a ser un alias de `/code-review`; la revisión en la nube es `/code-review ultra`, de la que `/ultrareview` (introducido en la v2.1.111, con `claude ultrareview` desde la v2.1.120) sigue siendo un alias (secciones 4.5 y 4.6) |
| v2.1.224 | Eliminado el tope de 200 subagents por sesión (se mantienen los límites de concurrencia y profundidad) |
| v2.1.243 | Ajustes `promptCacheTtl` y `subagentPromptCacheTtl` para elegir el TTL de la caché (sección 8.10) |
| v2.1.251 | `/effort` guarda un nivel distinto para cada modelo; `CLAUDE_CODE_SUBAGENT_MODEL` pasa a ser un valor por defecto que el `model` del frontmatter y la elección por invocación pueden sobrescribir; eventos de hook `PreModelSwitch` y `PostModelSwitch` |
| v2.1.257 | Soporte de Claude Fable 5.1, nuevo modelo detrás del alias `fable`; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impone un único modelo a todos los subagents; en auto mode, solicitud antes de la primera lectura fuera de los directorios de trabajo (`permissions.blockReadsOutsideWorkingDirectories`) |
| v2.1.259 | Managed setting `managedMcpServers`: la organización distribuye servidores MCP HTTP o SSE a todos los usuarios (sección 9.8) |
| v2.1.260 | En Fable 5.1 cambiar `/effort` a mitad de sesión ya no invalida la prompt cache; `/cost` indica la causa probable de los cache miss; panel `/diff` a pantalla completa (sección 8.10, Anexo D) |
| v2.1.261 | `/skill-doctor`: qué skills cargadas quedan sin usar y cuánto contexto cuestan (sección 10.5) |
| v2.1.265 | Los servidores MCP configurados como `http` que solo hablan el viejo HTTP+SSE recurren a SSE, como prevé la especificación (capítulo 11) |
| v2.1.271 | Workflows dinámicos: la guideline `medium` baja de 15 a 10 agentes y en los planes Pro el valor por defecto pasa a ser `small` (sección 15.11); campo `omitClaudeMd` en el frontmatter de los subagents |
| v2.1.274 | Cliente MCP v2 y negociación de la especificación 2026-07-28 por defecto también en Bedrock, Vertex, Foundry y en las instalaciones sin telemetría (capítulo 11) |
| v2.1.275 | `/plugin install <plugin> --marketplace <origen>` añade el marketplace antes de instalar (capítulo 14) |
| v2.1.277 | Soporte de `AGENTS.md`, leído en lugar de `CLAUDE.md` cuando este falta (capítulo 16) |
| v2.1.280 | Soporte de Claude Opus 5.5; Opus pasa a ser el modelo por defecto también en los planes Pro y Team Standard |
| v2.1.283 | `/doctor prompt-audit` para revisar `CLAUDE.md`, skills y agents escritos para modelos más antiguos; en los proveedores de terceros o con la telemetría desactivada las sesiones interactivas arrancan en auto mode cuando no hay ningún modo configurado |
| v2.1.284 | Soporte de Claude Sonnet 5.5, nuevo modelo `sonnet` por defecto; Ultracode pasa a ser un interruptor propio en el slider de `/effort` (sección 15.11); las sesiones interactivas en el terminal y en VS Code arrancan en auto mode en todos los planes y proveedores cuando no hay ningún modo configurado (sección 9.2) |
| v2.1.285 | `/resume` y `claude --resume` abren también una sesión en ejecución en segundo plano en lugar de rechazarla (sección 3.6); los comandos Bash en segundo plano se detienen tras un límite de tiempo (30 minutos por defecto, 2 horas como máximo) (sección 1.6) |
| v2.1.286 | `--bare` conecta solo los servidores MCP indicados en la línea de comandos y no inicia tareas en segundo plano (sección 15.7) |
| v2.1.288 | El límite de tiempo de los comandos en segundo plano se aplica solo en las sesiones desatendidas (`-p`, Agent SDK, CI, nube); terminal, app de escritorio y VS Code no tienen límite (sección 1.6) |
| v2.1.287 | Los mods: plugins con código ejecutado dentro de Claude Code que cambian su interfaz y su comportamiento; mod integrado *You should know* (sección 14.8) |
| v2.1.292 | Los servidores MCP locales (stdio) negocian la revisión 2026-07-28 por defecto en todas las instalaciones, Bedrock, Vertex y Foundry incluidos; `MCP_PROTOCOL_NEGOTIATION=legacy` restaura el viejo handshake (sección 11.3) |
| v2.1.293 | Soporte de Claude Haiku 5.5, nuevo modelo detrás del alias `haiku` en la API de Anthropic (sección 1.5, Anexo D) |
| v2.1.296 | El límite predeterminado de las descripciones de herramientas MCP cargadas por adelantado y de las instrucciones de los servidores pasa de 2.048 a 4.096 caracteres (sección 11.7) |

Para la lista viva y completa, con cada corrección y cada añadido, la fuente que hay que consultar sigue siendo el changelog oficial enlazado arriba.

---

> ← [Anexo B — Fuentes](anexo-b-fuentes.md) | [Índice](README.md) | [Anexo D — Cronología de los modelos](anexo-d-modelos.md) →
