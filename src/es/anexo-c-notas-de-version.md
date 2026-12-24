# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Anexo B — Fuentes](anexo-b-fuentes.md) | [Índice](README.md) | [Anexo D — Cronología de los modelos](anexo-d-modelos.md) →

---

## Anexo C — Notas de la versión

Claude Code publica casi cada día una nueva versión de la serie 2.x. Esta ficha vincula las funciones citadas en el libro con la versión en la que aparecieron. Para lo demás está el [changelog oficial](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

Los números de versión de este libro salen solo de ahí. Si la documentación indica uno distinto, vale el changelog. Si una función no figura en él, en el texto no hay número. El changelog no recoge las fechas de los lanzamientos: las de los hitos más antiguos vienen de los anuncios oficiales.

**Los hitos fundacionales (2024-2025).** Claude Code nace como proyecto interno de Anthropic en 2024.

- **24 de febrero de 2025**: sale como *limited research preview*. A lo largo del año llegan Plan Mode, el soporte de MCP y los hooks.
- **22 de mayo de 2025**: *general availability*.
- **9 de octubre de 2025**: el marketplace de plugins entra en beta pública. En los meses siguientes se consolidan las skills.

**Los lanzamientos de la serie 2.1 (2026).** Las versiones de la tabla van de febrero a diciembre de 2026. La cronología de los modelos, de Opus 4.5 a Sonnet 5.6, está en el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos). El libro está verificado con la v2.1.355, que contiene solo correcciones.


| Versión | Novedad principal |
|---|-----------------|
| v2.1.32 | Opus 4.6 (Anexo D); Agent Teams, en research preview (sección 12.7); Auto Memory (capítulo 7) |
| v2.1.45 | Sonnet 4.6 (Anexo D) |
| v2.1.59 | Auto Memory se gestiona con `/memory` (sección 7.8) |
| v2.1.63 | Hooks de tipo `http` (sección 13.2) |
| v2.1.105 | Un hook `PreCompact` puede bloquear la compactación (sección 13.3) |
| v2.1.111 | Opus 4.7 con el nivel de effort `xhigh`; auto mode para los suscriptores Max |
| v2.1.117 | En las builds nativas para macOS y Linux las herramientas `Glob` y `Grep` dejan paso a `bfs` y `ugrep` vía Bash (sección 1.6) |
| v2.1.118 | Hooks de tipo `mcp_tool` (sección 13.2) |
| v2.1.120 | En Windows Git for Windows ya no es obligatorio: en su ausencia la shell es PowerShell (sección 2.4) |
| v2.1.139 | `/goal`: condición de finalización comprobada en cada turno (sección 15.12) |
| v2.1.147 | `/code-review`: revisión del diff en busca de bugs de corrección (sección 4.5) |
| v2.1.154 | Opus 4.8; workflows dinámicos (sección 15.11); campo `defaultEnabled` en los plugins (sección 14.3) |
| v2.1.170 | Claude Fable 5, la clase por encima de Opus (Anexo D) |
| v2.1.178 | Agent Teams con un equipo implícito por sesión; reglas de permiso sobre los parámetros de las herramientas, como `Agent(model:opus)` (secciones 12.7 y 12.8) |
| v2.1.197 | Claude Sonnet 5, entonces modelo por defecto (Anexo D) |
| v2.1.198 | Los subagents se ejecutan en segundo plano por defecto; Explore hereda el modelo de la sesión, con tope en Opus (secciones 12.3 y 12.7) |
| v2.1.200 | El modo `default` pasa a llamarse *Manual*; se acepta también `manual` (sección 9.1) |
| v2.1.212 | `/fork` copia la conversación en una sesión en segundo plano; el comportamiento antiguo pasa a `/subtask` (sección 15.10) |
| v2.1.214 | Campo `modified` en el frontmatter de las memorias (sección 7.10) |
| v2.1.219 | Claude Opus 5 (Anexo D); subagents anidados hasta tres niveles por defecto (sección 12.7) |
| v2.1.234 | `CLAUDE_CODE_PROJECT_DIR_NAME` para elegir la carpeta del proyecto (sección 7.9) |
| v2.1.243 | Opciones `promptCacheTtl` y `subagentPromptCacheTtl` para la duración de la caché (sección 8.10) |
| v2.1.248 | `experimental.cacheTtl` en el frontmatter de los subagents (sección 12.4) |
| v2.1.251 | `/effort` guarda un nivel para cada modelo (sección 4.5); `CLAUDE_CODE_SUBAGENT_MODEL` pasa a ser un valor por defecto (sección 12.8); eventos de hook `PreModelSwitch` y `PostModelSwitch` (sección 13.3) |
| v2.1.257 | Claude Fable 5.1 (Anexo D); `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impone un único modelo a los subagents (sección 12.8); `permissions.blockReadsOutsideWorkingDirectories` (sección 9.4) |
| v2.1.259 | Managed setting `managedMcpServers`: la organización distribuye servidores MCP remotos (sección 11.6) |
| v2.1.261 | `/skill-doctor`: cuánto contexto cuestan las skills y cuáles quedan sin usar (sección 10.5) |
| v2.1.265 | Los servidores MCP `http` que solo hablan el antiguo HTTP+SSE pasan por sí solos a SSE (sección 11.2) |
| v2.1.271 | Campo `omitClaudeMd` en el frontmatter de los subagents (sección 12.4); la guideline `medium` de los workflows baja a 10 agentes y en Pro el valor por defecto es `small` (sección 15.11) |
| v2.1.275 | Las skills habilitadas en claude.ai llegan también al terminal (sección 10.2); `/plugin install <plugin> --marketplace <origen>` (sección 14.4) |
| v2.1.277 | Soporte de `AGENTS.md`, leído cuando falta un `CLAUDE.md` (sección 16.7) |
| v2.1.280 | Claude Opus 5.5 (Anexo D) |
| v2.1.283 | `/doctor prompt-audit` revisa las instrucciones escritas para modelos más antiguos (sección 7.2) |
| v2.1.284 | Claude Sonnet 5.5 (Anexo D); las sesiones interactivas arrancan en auto mode, si no has configurado otra cosa (sección 9.5); Ultracode pasa a ser un interruptor aparte (sección 15.11) |
| v2.1.285 | `/resume` abre también una sesión que se está ejecutando en segundo plano (sección 3.6) |
| v2.1.286 | `--bare` conecta solo los servidores MCP indicados en la línea de comandos (sección 15.7); la skill `verify` arranca antes de los commits (sección 10.2) |
| v2.1.287 | Los mods: plugins con código ejecutado dentro de Claude Code (sección 14.8) |
| v2.1.288 | El límite de tiempo de los comandos en segundo plano vale solo en las sesiones desatendidas (sección 1.6); `claude project purge` pasa a ser `claude purge` |
| v2.1.293 | Claude Haiku 5.5 (sección 1.5, Anexo D) |
| v2.1.295 | `"onFailure": "block"` en los hooks `command` y `http`: si el hook falla, la acción se bloquea (sección 13.2) |
| v2.1.296 | Campo `autoCompactWindow` en el frontmatter de los subagents (sección 12.4); instrucciones de los servidores MCP de hasta 4.096 caracteres (sección 11.7) |
| v2.1.299 | Idle compaction: las conversaciones grandes y paradas se compactan antes de que caduque la caché (sección 8.5) |
| v2.1.304 | Tool search activo también detrás de un gateway (sección 11.7); después de una compactación Claude vuelve a recibir la lista de skills (sección 8.5) |
| v2.1.311 | `ultrathink` lleva el turno a effort `xhigh` en el terminal (sección 6.4.1) |
| v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories` (sección 9.4); los hooks sobre `Bash` ven también los comandos de Monitor (sección 13.4) |
| v2.1.316 | `CLAUDE_CODE_DISABLE_ULTRATHINK` y `ultrathink` también en VS Code (secciones 4.5 y 6.4.1); `CLAUDE_CODE_SUBAGENT_EFFORT` (sección 12.8) |
| v2.1.317 | Un subagent en un modelo distinto usa el effort guardado para ese modelo (sección 12.8) |
| v2.1.319 | Tareas MCP en segundo plano (sección 11.2); `permissions.denyInsteadOfPrompting` (sección 9.5); subagents terminados que se pueden reabrir desde `/tasks` (sección 12.4); con la sandbox las skills anidadas no se cargan solas (sección 10.4) |
| v2.1.321 | Claude Fable 5.2 (Anexo D); en auto mode y con el bypass los mods escritos por Claude se activan sin preguntar (sección 14.8) |
| v2.1.323 | Code Mode, experimental (sección 16.2); `engines["claude-code"]` en los plugins (sección 14.6); `/security-review` pide confirmación cuando lo lanza Claude (sección 4.5) |
| v2.1.325 | Los comandos en la sandbox siguen los permisos normales: el auto-allow hay que activarlo (sección 9.8); `/loop` pide confirmación para las skills con `allowed-tools` o hooks (secciones 10.6 y 15.13) |
| v2.1.326 | Con `opusplan` la compactación en Plan Mode usa Opus (sección 5.5) |
| v2.1.327 | `claude mcp add-json <name> -` lee el JSON de stdin (sección 11.3); `/tui classic` (sección 4.6) |
| v2.1.328 | Auto mode con Opus 4.6 y Sonnet 4.6 en Bedrock, Google Cloud y Foundry (sección 9.5); `onFailure` también en los hooks `mcp_tool` (sección 13.2) |
| v2.1.330 | Las tareas de `/loop` duran hasta 30 días en lugar de 7 (sección 15.13) |
| v2.1.331 | `optionalDependencies` en los plugins (sección 14.6) |
| v2.1.332 | Evento de hook `PreSkillShellCommand` (sección 13.3); skills desde los servidores MCP, en beta (sección 11.2); las rutinas pasan a llamarse cloud scheduled tasks (sección 15.13) |
| v2.1.333 | `/code-review` sigue el `REVIEW.md` del repositorio (sección 4.5); un mod puede dibujar sobre la solicitud de permiso (sección 14.8) |
| v2.1.334 | Ventana de auto-compact por defecto de unos 400.000 tokens, en despliegue gradual (sección 8.5); `REVIEW.md` también en las subcarpetas (sección 4.5) |
| v2.1.335 | Evento de hook `Interrupt` (sección 13.3); `claude mcp add --web` (sección 11.3) |
| v2.1.336 | `used_percentage` de la status line se refiere a la ventana de auto-compact (sección 8.3) |
| v2.1.337 | `claude -p` sale con código 1 si el auto mode no ha podido revisar una acción (secciones 9.5 y 15.7); `/plugin install` acepta una dirección Git (sección 14.4) |
| v2.1.339 | `/plugin install <nombre>@<marketplace>` instala enseguida con scope user; las sesiones abiertas cargan por sí solas los plugins nuevos (secciones 14.4 y 14.8) |
| v2.1.340 | En `acceptEdits` `mv` pide siempre confirmación (sección 9.1) |
| v2.1.341 | La sandbox oculta las credenciales más comunes (secciones 9.4 y 9.8); `--allow-account-switch` para retomar con `-p` la sesión de otra cuenta (sección 15.7) |
| v2.1.345 | En auto mode los hooks de skills, comandos y subagents no pueden aprobar (secciones 9.5 y 13.5) y el auto-allow de la sandbox no tiene efecto (sección 9.8); `p` en `/workflows` retoma un workflow detenido (sección 15.11); Claude Tag sale de la beta en Team y Enterprise (sección 16.2); `/release-notes` pasa a ser `/changelog` (sección 4.6) |
| v2.1.346 | El auto mode revisa las modificaciones de Claude en los scripts de los hooks (sección 13.7) |
| v2.1.347 | Con `CLAUDE_CONFIG_DIR` las instrucciones de `~/.claude` ya no se cargan (secciones 2.8 y 7.5); `rm` de la home o del disco rechazado (sección 9.5); las reglas `allow` no cubren los comandos lanzados por `xargs` (sección 9.3); `$N` de una cifra en las skills (sección 10.1) |
| v2.1.348 | `MEMORY.md` ya no se presenta a Claude como instrucciones que seguir al pie de la letra (sección 7.13); adjuntos en la entrada de `UserPromptSubmit` (sección 13.5) |
| v2.1.349 | Límite por defecto de subagents en paralelo de 20 a 64, o 32 con poca memoria (sección 12.7); eventos desde los servidores MCP, en beta (sección 11.2); cada colaborador instala los plugins de proyecto (sección 14.4) |
| v2.1.352 | Reglas `deny` y `ask` sobre un parámetro de las herramientas MCP (sección 11.6); aviso si `CLAUDE_CONFIG_DIR` empieza por `~` (sección 2.8) |
| v2.1.353 | Skills de los servidores MCP disponibles para todos (sección 10.4); `disableAllHooks` y `disableSkillShellExecution` del usuario prevalecen sobre el `settings.json` del proyecto (secciones 10.6 y 13.7); los hooks `mcp_tool` en algunos casos bloquean la acción si se cae el servidor (sección 13.2); en un repositorio sin commits las sesiones en segundo plano modifican directamente la carpeta (sección 15.13) |
| v2.1.354 | Opus 5.6 y Sonnet 5.6 (Anexo D); `Shift+↑` y `Shift+↓` para el effort (sección 4.7); condiciones de `/goal` de hasta 8.000 caracteres (sección 15.12); aviso si `MEMORY.md` supera el límite (sección 7.10); `prompt-audit` revisa también las memorias (sección 7.2) |

---

> ← [Anexo B — Fuentes](anexo-b-fuentes.md) | [Índice](README.md) | [Anexo D — Cronología de los modelos](anexo-d-modelos.md) →
