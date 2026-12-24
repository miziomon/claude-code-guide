# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Workflows avanzados y consejos](15-workflows-avanzados.md) | [Índice](README.md) | [17. Conclusiones: por qué la CLI y no solo el chat](17-conclusiones.md) →

---

## 16. Los harness: Claude Code y los otros agentes de programación

En la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente) separamos el **modelo**, que razona y produce texto, del **harness**. El harness es el programa que da al modelo acceso a archivos, shell y web, y gestiona el ciclo agéntico, el contexto y los permisos. Aquí ponemos Claude Code junto a otros harness de programación y los medimos con la misma vara.

¿Por qué una comparación en un libro sobre Claude Code? Por tres razones prácticas:

- **El mismo modelo rinde de forma distinta en harness distintos.** Cambian las herramientas, la compactación, las confirmaciones y las instrucciones de sistema. Conviene saberlo cuando juzgas «la IA».
- **Claude Code no es la única elección sensata.** Con otros modelos, requisitos de open source o restricciones sobre los proveedores puede convenir otra cosa.
- **Muchos conceptos de este libro valen también en otros sitios.** Instrucciones persistentes, skills, MCP, hooks y subagents existen ya también en los otros harness, con nombres y detalles distintos.

Este es el capítulo que envejece más deprisa: productos, modelos, precios y funciones cambian en cuestión de semanas. Antes de una compra vuelve a consultar las fuentes oficiales, enumeradas en el [Anexo B](anexo-b-fuentes.md#anexo-b--fuentes).

>
> **Datos verificados el 22 de diciembre de 2026.** Hemos releído la documentación de Claude Code, Codex y OpenCode, sus precios y las páginas oficiales de las herramientas de la sección 16.6. Donde el texto indica otra fecha, vale esa.
>

### 16.1 Criterios de comparación: el esquema común

Cada harness se describe con el mismo esquema de diez apartados.

1. **Modelos compatibles**: solo los del fabricante o también de terceros, incluidos los modelos locales.
2. **Arquitectura**: código abierto o cerrado, licencia, lenguaje, instalación.
3. **Ciclo agéntico, permisos y sandbox**: qué puede hacer sin preguntar, y si el sistema operativo lo aísla.
4. **Herramientas nativas**: las que el modelo encuentra ya listas.
5. **Extensibilidad**: instrucciones persistentes (`CLAUDE.md`, `AGENTS.md`), skills, plugins, hooks, MCP, subagents o equivalentes.
6. **UX**: terminal, extensiones para IDE, app de escritorio, web.
7. **Contexto y costes**: compactación, formas de acceso (suscripción, API key, créditos).
8. **Puntos fuertes**.
9. **Límites**.
10. **Para quién es adecuado**.

Dos precisiones. La primera: el esquema compara los harness, no los modelos. Una parte considerable del resultado depende del modelo y del nivel de razonamiento.

La segunda: la seguridad tiene dos niveles. Las reglas de permiso deciden cuándo el harness pide confirmación. La sandbox es un cercado impuesto por el sistema operativo. Vale también cuando un comando hace algo que las reglas no habían previsto, por ejemplo un script de Python que abre archivos por su cuenta. La diferencia importa cuando dejas al agente trabajar solo.

### 16.2 Claude Code (Anthropic)

De Claude Code este libro lleva hablando quince capítulos. Aquí fijamos los puntos de comparación y remitimos a los capítulos para lo demás.

**Modelos compatibles.** Solo modelos Claude. Puedes acceder de tres maneras:

- con una suscripción Pro, Max, Ultra, Team o Enterprise;
- con una cuenta Console y una API key;
- desde un proveedor cloud: Amazon Bedrock, Claude Platform on AWS, Agent Platform de Google Cloud (antes Vertex AI) o Microsoft Foundry.

El plan gratuito de claude.ai no incluye Claude Code. Anthropic no da soporte al enrutamiento hacia modelos que no sean Claude a través de un gateway. La elección del modelo y del effort está en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude) y, para `opusplan`, en el [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir).

**Arquitectura.** Software propietario de código cerrado. El repositorio público `anthropics/claude-code` contiene README, changelog, ejemplos y plugins, no el código del producto. La licencia dice: «© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service». Se instala como binario nativo, con el instalador oficial, Homebrew, WinGet, apt, dnf, apk o npm. Los detalles están en el [capítulo 2](02-instalacion.md#2-instalación-y-configuración).

**Ciclo agéntico, permisos y sandbox.** Los modos de permiso son seis: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` y `bypassPermissions`. A estos se suman las reglas `allow`, `ask` y `deny` por herramienta y patrón. Las reglas `deny` valen siempre, también en `bypassPermissions`. Desde la v2.1.284 las sesiones interactivas en el terminal y en VS Code arrancan en auto mode, si no has configurado otra cosa. Un classifier evalúa las acciones en tu lugar.

La sandbox del sistema operativo afecta a los comandos de shell y a sus procesos hijos. Está desactivada hasta que la activas con `/sandbox`. Usa Seatbelt en macOS y bubblewrap en Linux y WSL2, y hace pasar la red por un proxy sin dominios preautorizados. Windows nativo y WSL1 no son compatibles. La documentación advierte de que no es una frontera de seguridad: quien consigue elegir los comandos, por ejemplo con un repositorio malicioso, puede saltársela. Los detalles están en el [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles).

**Herramientas nativas.** Las herramientas cubren lectura y modificación de archivos, búsqueda, shell, web, subagents, lista de tareas, plan mode, worktrees, programación de tareas, skills, MCP y preguntas al usuario. En macOS, Linux y WSL la búsqueda pasa por `find` y `grep` vía shell, en versiones integradas de `bfs` y `ugrep`. Las herramientas Glob y Grep no están activas ahí por defecto, pero vuelven si deniegas la herramienta Bash en los permisos.

Desde la v2.1.323 existe también Code Mode, experimental y desactivado por defecto. Claude escribe código JavaScript que llama a varias herramientas en un solo paso, en lugar de pedirlas una a una. Los límites y la activación están en la [documentación](https://code.claude.com/docs/en/code-mode).

**Extensibilidad.** Es el área en la que Claude Code está más desarrollado:

- `CLAUDE.md` jerárquicos y Auto Memory ([capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory));
- skills ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión));
- MCP ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos));
- subagents ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado));
- hooks ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code));
- plugins con marketplace ([capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles));
- desde la v2.1.287 los mods, plugins en JavaScript o TypeScript que se ejecutan dentro de Claude Code, rediseñan su interfaz e interceptan herramientas y prompts ([sección 14.8](14-plugins.md#148-mods-plugins-que-cambian-claude-code-desde-dentro)).

El mapa de conjunto está en la [sección 14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa). Claude Code lee también `AGENTS.md`, en ciertas condiciones: las encuentras en la sección 16.7.

**UX.** La CLI es la superficie completa. Alrededor están la extensión para VS Code, el plugin para JetBrains (en beta), la app de escritorio (macOS y Windows, Linux en beta), la web y la app móvil de Claude. Se integra con GitHub Actions y GitLab CI/CD. En Slack está Claude Tag, disponible para los planes Team y Enterprise. Todas las superficies usan el mismo motor. Para construir agentes propios está el Agent SDK, en Python y TypeScript, con el mismo ciclo y las mismas herramientas.

**Contexto y costes.** La compactación es manual o automática, `/context` muestra adónde van los tokens y los modelos que lo admiten tienen una ventana de 1M. De ello habla el [capítulo 8](08-contexto.md#8-gestión-del-contexto). A 22 de diciembre de 2026 los planes individuales son tres:

- Pro: 20 dólares al mes;
- Max: 100 dólares al mes, con 5x el uso de Pro cada cinco horas y cada semana;
- Ultra: 200 dólares al mes, con 10x el uso de Pro a la semana y sin la ventana de cinco horas para las cuentas verificadas.

El uso vía API es por consumo. La tabla completa está en la [sección 2.1](02-instalacion.md#21-planes-compatibles).

**Puntos fuertes.** El sistema de extensión es el más amplio de los tres: hooks con muchos eventos, plugins y mods, subagents con elección del modelo, Auto Memory. Las superficies son muchas y el motor es uno solo. Puedes usarlo también a través de los grandes proveedores cloud, con los que la empresa quizá ya tenga un contrato.

**Límites.** Está ligado a los modelos Claude. El código es cerrado: no puedes modificar el ciclo agéntico, y una actualización puede cambiar el comportamiento sin que veas por qué. Los mecanismos son muchos y hay que estudiarlos. Por último, la sandbox hay que activarla a mano y no cubre Windows nativo.

**Para quién es adecuado.** Para quien ya ha elegido los modelos Claude y para los equipos que quieren reglas comunes de permisos, hooks y plugins. Para quien pasa del terminal al IDE y a la web con la misma configuración.

### 16.3 OpenAI Codex

**Qué se entiende hoy por «Codex».** El nombre designa una familia de productos de OpenAI:

- la Codex CLI, el agente de terminal, open source;
- la extensión para IDE, para VS Code, Grok Build (antes Cursor) y Devin Desktop (antes Windsurf); Xcode y JetBrains tienen integraciones propias;
- Codex Cloud, que ejecuta las tareas en entornos cloud, con o sin un repositorio de GitHub o GitLab;
- la experiencia Codex dentro de la app de escritorio de ChatGPT, en la que la app Codex se integró en julio de 2026.

Están además la code review en GitHub (`@codex review`), una GitHub Action y un SDK. La documentación está en `learn.chatgpt.com`. Aquí nos centramos en la CLI, el equivalente directo de Claude Code.

**Modelos compatibles.** Con el acceso de ChatGPT, Codex usa los modelos de OpenAI. La documentación recomienda dos: **GPT-6.3 Astra** para el trabajo complejo y **GPT-6.2 Sol** para las tareas de todos los días. Siguen disponibles GPT-6.1 Terra, rápido y eficiente, y GPT-6 Luna, para tareas acotadas y de alto volumen. Los modelos antiguos desaparecen deprisa: GPT-5.5 se retiró el 14 de octubre de 2026 para quien accede con ChatGPT. Desde el 23 de diciembre las conversaciones con GPT-5.6 Sol y Terra pasan solas a los sucesores.

A diferencia de Claude Code, Codex admite proveedores de terceros (`model_provider` en `config.toml`). Entre los integrados están Ollama, LM Studio y Amazon Bedrock. El flag `--oss` hace funcionar el agente con un modelo local. Hay una restricción: un proveedor personalizado debe exponer un endpoint compatible con la Responses API de OpenAI. Los que solo ofrecen Chat Completions no funcionan.

**Arquitectura.** La CLI es open source con licencia **Apache-2.0** en el repositorio `openai/codex`, escrita casi por completo en Rust. Ahí encuentras también el SDK y el app server. La extensión para IDE y Codex Cloud no son open source. Se instala con el script oficial, npm (`@openai/codex`), Homebrew o los binarios de las releases de GitHub.

**Ciclo agéntico, permisos y sandbox.** La seguridad combina dos elecciones. El modo de sandbox puede ser `read-only`, `workspace-write` o `danger-full-access`. La política de aprobación puede ser `on-request`, `never` o una configuración granular. En las carpetas bajo control de versiones Codex propone `workspace-write` con `on-request`: lee, modifica y lanza comandos en el workspace, y pide confirmación para salir de él. En las demás carpetas arranca en solo lectura.

La sandbox está **activa por defecto**, con la red cerrada. Es a nivel de sistema operativo en las tres plataformas: Seatbelt en macOS, bubblewrap en Linux y WSL2, una sandbox nativa en Windows. Los directorios `.git`, `.agents`, `.codex` y `.aws` se mantienen en solo lectura incluso en el workspace. En Codex Cloud el acceso a Internet se regula por entorno, también con una lista de dominios.

El flag `--yolo`, alias de `--dangerously-bypass-approvals-and-sandbox`, quita la sandbox y las confirmaciones. Valen las mismas advertencias que para `bypassPermissions`, en la [sección 9.5](09-seguridad.md#95-modos-peligrosos). Un revisor automático (`auto_review`) puede evaluar las solicitudes de aprobación en tu lugar, un poco como el auto mode de Claude Code.

**Herramientas nativas.** La documentación no tiene una lista única: en las distintas referencias aparecen la shell, `apply_patch` para modificar los archivos, `view_image`, `update_plan` para el plan y `spawn_agent` para los subagents. Están además la búsqueda web y las herramientas de los servidores MCP. La búsqueda web usa un índice en caché; con `--search` pasa a ser en vivo. Codex modifica los archivos con un parche, Claude Code sustituyendo cadenas. También Codex tiene su propio Code Mode, todavía en desarrollo y desactivado por defecto.

**Extensibilidad.** Los mecanismos son muy parecidos a los de Claude Code, a veces con los mismos nombres.

- **`AGENTS.md`** es el archivo de instrucciones persistentes: uno global en `~/.codex/`, y luego uno por cada nivel desde la raíz del repositorio hasta el directorio actual. Codex los concatena, y las instrucciones más cercanas prevalecen. `AGENTS.override.md` tiene precedencia. El total está limitado a 32 KiB por defecto y `/init` genera el esqueleto.
- **Configuración** en `~/.codex/config.toml` y, para los proyectos de confianza, en `.codex/config.toml`. El mismo archivo vale para CLI, IDE y app de escritorio.
- **MCP** como cliente, con servidores STDIO y Streamable HTTP (`codex mcp add`). El comando que exponía Codex como servidor MCP se ha eliminado: en su lugar está el app server.
- **Skills** en formato `SKILL.md`, basadas en el estándar abierto Agent Skills. Codex las busca en `.agents/skills` y en `$HOME/.agents/skills`, y se invocan con el prefijo `$`.
- **Hooks** con eventos que conoces del [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code): `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` y otros.
- **Subagents** activos por defecto, con tres agentes integrados (`default`, `worker`, `explorer`) y agentes propios en archivos TOML (`~/.codex/agents/`, `.codex/agents/`).
- **Plugins** que agrupan skills, servidores MCP y hooks, con marketplace.

El comando `/import` lleva a Codex instrucciones, configuración, skills, hooks, subagents y chats recientes de Claude Code o Cursor. El camino inverso existe: en Claude Code `/import codex` ([sección 3.2](03-primer-proyecto.md#32-paso-2-inicializa-el-proyecto)) trae archivos de instrucciones, servidores MCP, comandos, subagents y skills. Funciona también con Gemini CLI y Cursor, y con `--dry-run` ves la vista previa sin escribir nada.

**UX.** La CLI tiene muchos slash commands: `/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`. Para scripts y CI está el modo no interactivo `codex exec`. Puedes adjuntar imágenes y pasar una sesión a la app de escritorio con `/app`. El comando `/review` revisa los cambios sin tocar los archivos.

**Contexto y costes.** `/compact` resume la conversación, y la compactación automática se dispara en un umbral configurable. En la API, GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra y GPT-6 Luna tienen una ventana de 1,05 millones de tokens y una salida máxima de 128K. En Codex el contexto por defecto es más pequeño: 272.000 tokens para GPT-6.3 Astra y 500.000 para GPT-6.2 Sol.

Codex está incluido en todos los planes de ChatGPT, con diferencias sustanciales (precios a 22 de diciembre de 2026):

- Free (0 dólares) y Go (8 dólares al mes): solo GPT-6 Luna, en la app de escritorio;
- Plus (20 dólares al mes): web, CLI, IDE, iOS y escritorio, con GPT-6.3 Astra y GPT-6.2 Sol;
- Pro (desde 100 dólares al mes, con niveles de 200 y 500): por ahora sin la ventana de cinco horas;
- Business: 20 dólares por usuario al mes con facturación anual, 25 con la mensual.

Los límites de Plus son estimaciones de mensajes cada cinco horas y cambian mucho de un modelo a otro. Algunos planes tienen también límites semanales. Agotada la cuota, en Plus y Pro puedes comprar créditos. Los mensajes locales y los chats en la nube consumen la misma cuota. Con una API key pagas por consumo, pero pierdes las funciones cloud, como la code review en GitHub y Slack.

**Puntos fuertes.** La CLI es open source y la sandbox está activa por defecto, también en Windows nativo. Codex acepta proveedores de terceros y modelos locales. Las extensiones ya son comparables a las de Claude Code y siguen estándares compartidos (`AGENTS.md`, Agent Skills, MCP). Usa la suscripción a ChatGPT, que muchos ya tienen.

**Límites.** La mejor experiencia sigue ligada a los modelos de OpenAI y al login de ChatGPT, y los proveedores externos deben hablar la Responses API. El ritmo de cambio es altísimo: entre GPT-6.2 Astra (17 de noviembre de 2026) y GPT-6.3 Astra (11 de diciembre) pasaron menos de cuatro semanas.

**Para quién es adecuado.** Para quien tiene una suscripción a ChatGPT o trabaja con los modelos de OpenAI, y para quien quiere un harness open source con una sandbox activa desde el primer momento. También para los equipos en Windows que quieren aislamiento sin pasar por WSL.

### 16.4 OpenCode

**Quién lo desarrolla.** OpenCode es un agente de programación open source de **Anomaly** (en los términos de servicio, Anomaly Innovations, Inc.). El repositorio oficial es `anomalyco/opencode`, y la antigua dirección `sst/opencode` redirige ahí. Atención a la homonimia: `opencode-ai/opencode` es otro proyecto, archivado y continuado con el nombre Crush. Parte siempre de `opencode.ai`.

Esta ficha describe OpenCode 2, publicado en septiembre de 2026. Muchas guías en la red hablan todavía de la versión 1, que tiene nombres de herramientas, formato de los permisos y plugins distintos.

**Modelos compatibles.** Aquí es donde OpenCode más se distingue, porque no depende de un proveedor. Usa el catálogo Models.dev, que en diciembre de 2026 enumera más de 300 proveedores, y reconoce por sí solo los modelos locales de Ollama, LM Studio y vLLM. Puedes acceder también con una suscripción ChatGPT Plus o Pro, o con GitHub Copilot.

Con Claude tienes dos caminos. El primero es una API key. El segundo es el proveedor Claude Agent, que según la documentación de OpenCode usa tu plan de Claude a través de Claude Code, instalado en la misma máquina. Claude Code llama al modelo, mientras que las herramientas, los permisos, la compactación y los subagents son los de OpenCode. Tus `CLAUDE.md`, los hooks y los servidores MCP de Claude Code no se cargan. Según el centro de ayuda de Anthropic, el uso desde apps de terceros consume los límites del plan.

El equipo vende además dos servicios opcionales. OpenCode Console da acceso a modelos seleccionados, por consumo. OpenCode Go es una suscripción a modelos de programación abiertos: 10 dólares al mes, 40 para Go Plus, 20 por persona para Go Teams. Los límites son en dólares, por cada modelo.

**Arquitectura.** La licencia es **MIT**, el código está en Rust y TypeScript. La arquitectura es cliente/servidor: `opencode` inicia un servidor en segundo plano, y la TUI es solo uno de los clientes posibles. `opencode serve` lanza únicamente el servidor, con una API HTTP descrita en OpenAPI 3.1. Hay también un SDK. Se instala con el script oficial, con npm, Bun, pnpm o Yarn, con Homebrew o con Docker. Los gestores de paquetes de Windows no se admiten: ahí usa npm o descarga el binario.

**Ciclo agéntico, permisos y sandbox.** Los agentes primarios son dos. Build es el agente por defecto y puede usar todas las herramientas. Plan explora y planifica, y no puede modificar los archivos del proyecto. Los permisos son una lista ordenada de reglas con acción, recurso y efecto (`allow`, `ask` o `deny`). Vale la última regla que coincide. Por ejemplo, esta pide confirmación antes de cada push:

```json
{ "action": "shell", "resource": "git push *", "effect": "ask" }
```

Lo que hay que conocer es el valor por defecto: **casi todo es `allow`**, incluido el acceso a las carpetas fuera del proyecto. La excepción es la lectura de los archivos `.env`, que pide confirmación. La shell se ejecuta con los mismos poderes que tu usuario, y en la documentación no hemos encontrado una sandbox del sistema operativo. Si quieres aislamiento tienes que procurártelo tú, con un contenedor, una VM o un usuario dedicado.

**Herramientas nativas.** Las principales son `read`, `write`, `edit`, `patch` (para los modelos GPT, en lugar de `edit` y `write`), `glob`, `grep`, `shell`, `webfetch`, `websearch`, `skill`, `question` y `subagent`. Para la búsqueda web eliges un servicio externo, como Exa o Tavily. La herramienta `execute` es el Code Mode de OpenCode: el agente escribe JavaScript para combinar varias herramientas, y por defecto también los servidores MCP pasan por ahí. Los subagents integrados son General, para los trabajos de varios pasos, y Explore, que busca y lee sin modificar. Se ejecutan siempre en segundo plano.

**Extensibilidad.**

- **`AGENTS.md`** es el archivo de instrucciones, en la raíz, en las subcarpetas y en `~/.config/opencode/AGENTS.md`. En las carpetas donde falta, OpenCode lee `CLAUDE.md`; para las instrucciones globales recurre a `~/.claude/CLAUDE.md`. La variable `OPENCODE_DISABLE_CLAUDE_CODE` apaga esta compatibilidad. El campo `instructions` de `opencode.json` añade otros archivos, también con glob o URL.
- **Configuración** en `opencode.json` (o `.jsonc`), en varios niveles: de sistema, global y de proyecto. Las *policies* permiten a una organización prohibir proveedores o comandos.
- **Skills** en formato `SKILL.md`, buscadas en `.opencode/skills`, `.claude/skills` y `.agents/skills`, y en los directorios globales correspondientes. Las skills escritas para Claude Code se cargan sin conversiones.
- **Agentes personalizados** como archivos Markdown en `.opencode/agents/` o en la configuración JSON.
- **MCP** locales y remotos, con OAuth. Sus herramientas consumen contexto: añade solo los servidores que hagan falta.
- **Plugins** en JavaScript o TypeScript, que añaden herramientas, hooks, comandos, agentes y partes de la interfaz. Los escritos para la versión 1 hay que adaptarlos.

**UX.** La superficie principal es la TUI. Están además la app de escritorio para macOS, Windows y Linux, la interfaz web y una app para el teléfono, que se conectan con `opencode pair`. Los editores que hablan el Agent Client Protocol, como Zed, lo usan con `opencode acp`. Para scripts y CI está `opencode run`. Los comandos `/undo` y `/redo` actúan también sobre los archivos, pero solo dentro de un repositorio Git.

**Contexto y costes.** La compactación automática está activa por defecto. Resume la conversación cerca del límite y conserva los últimos 15.000 tokens, más o menos. OpenCode es gratuito: pagas el modelo, con una API key, una suscripción compatible, la Console o Go.

**Puntos fuertes.** Eliges el modelo que quieres, también local o abierto. La licencia MIT y la arquitectura cliente/servidor ayudan a quien lo integra en un producto. Lee `CLAUDE.md` y `.claude/skills`, así que probarlo en un proyecto ya preparado para Claude Code cuesta poco.

**Límites.** Los valores por defecto son permisivos. Antes de dejarlo trabajar solo sobre código importante, configura los permisos o usa un entorno aislado. La calidad depende del modelo que elijas. La versión 2 ha perdido algo: la integración con los language servers ya no está y la lista de tareas está desactivada por defecto. El proyecto se mueve deprisa, con varias releases a la semana.

**Para quién es adecuado.** Para quien usa modelos abiertos o locales por coste, privacidad o soberanía de los datos, y para quien quiere comparar varios modelos en la misma tarea. También para quien tiene que integrar un agente en un producto propio vía HTTP.

### 16.5 Tabla comparativa

Las dos tablas resumen las secciones anteriores. Las excepciones están en el texto.

**El producto**

| Criterio | Claude Code (Anthropic) | Codex CLI (OpenAI) | OpenCode (Anomaly) |
|---|-----|-----|-----|
| **Código** | Cerrado, propietario | Apache-2.0, Rust (IDE y cloud cerrados) | MIT, Rust y TypeScript |
| **Modelos** | Solo Claude (también vía Bedrock, Google Cloud, Foundry) | OpenAI; terceros vía Responses API; locales | Casi todos los proveedores; locales |
| **Acceso** | Planes de pago, API | Planes ChatGPT, API key | Gratuito; pagas al proveedor |
| **Superficies** | CLI, VS Code, JetBrains, escritorio, web, móvil | CLI, IDE, app ChatGPT, cloud | TUI, escritorio, web, móvil, editores vía ACP, servidor HTTP |
| **Ideal para** | Quien usa los modelos Claude | Quien tiene ChatGPT o quiere la sandbox | Quien quiere libertad de modelo |

**El agente**

| Criterio | Claude Code | Codex CLI | OpenCode |
|---|-----|-----|-----|
| **Permisos** | 6 modos, reglas allow/ask/deny, auto mode | Sandbox + política de aprobación, auto review | Reglas allow/ask/deny; casi todo allow |
| **Sandbox del SO** | Hay que activarla; no en Windows nativo | Activa por defecto, también en Windows | No documentada |
| **Herramientas nativas** | Archivos, búsqueda, shell, web, subagents, lista de tareas, programación, skills, MCP | Shell, parches, plan, subagents, búsqueda web, MCP | Archivos, búsqueda, shell, web, skills, subagents, `execute` |
| **Instrucciones** | `CLAUDE.md` o `AGENTS.md` | `AGENTS.md` jerárquico | `AGENTS.md` o `CLAUDE.md` |
| **Extensiones** | Skills, MCP, hooks, subagents, plugins, mods | Skills, MCP, hooks, subagents, plugins | Skills, MCP, plugins TS, agentes personalizados |
| **Compactación** | Manual y automática, ventanas de 1M | `/compact`, automática con umbral configurable | Automática por defecto, conserva los últimos intercambios |

### 16.6 El resto del panorama

Alrededor de estos tres hay un mercado abarrotado, en el que cada mes alguien nace, cambia de nombre, es adquirido o cierra. Este es un mapa, no una clasificación, de los harness con un peso real en diciembre de 2026.

**Los grandes proveedores cloud.**

- **Antigravity CLI y Gemini CLI (Google)**: Gemini CLI es open source, con licencia Apache 2.0. El 19 de mayo de 2026 Google anunció su paso a Antigravity CLI (comando `agy`). La nueva CLI está escrita en Go, coordina varios agentes y no es open source. Desde el 18 de junio de 2026 Gemini CLI ya no atiende a las cuentas gratuitas, Google AI Pro y Ultra. Sigue disponible para los clientes de Gemini Code Assist Standard y Enterprise y para quien tiene claves API de pago. El README advierte, sin embargo, de que no está optimizada para los modelos Gemini 4.

- **GitHub Copilot CLI**: incluida en todos los planes de Copilot, del gratuito a Max (100 dólares al mes), con licencia propietaria. Tiene plan mode, autopilot, subagents, MCP, hooks, plugins y skills, y una sandbox local que se activa con `/sandbox enable`. Puedes elegir entre modelos de varios fabricantes, incluidos Claude, GPT y Gemini. Con `/delegate` pasas el trabajo a Copilot en la nube. Conviene a quien ya trabaja dentro de GitHub.

- **Kiro CLI (AWS)**: heredera de la Amazon Q Developer CLI, lanzada el 17 de noviembre de 2025 junto con el IDE Kiro, que apuesta por el desarrollo guiado por especificaciones. Desde la versión 3.0 usa el mismo harness que el IDE y la versión web. Tiene agentes personalizados, hooks, skills, MCP y el modo headless para la CI/CD, también en Windows. Por defecto un selector automático (Auto) elige el modelo, pero puedes indicar uno de Anthropic, OpenAI, xAI o de pesos abiertos. Hay un plan gratuito; los de pago parten de 20 dólares al mes. Es la elección natural para los equipos que están en AWS.

**IDE-first.**

- **Grok Build (antes Cursor)**: en agosto de 2026 SpaceX compró Cursor, y en otoño lo unió a su propio agente Grok Build. Cursor se ha convertido en la app de escritorio. La antigua CLI de Cursor se ha integrado en la TUI `grok`, que usa su harness. Tiene plan mode, hooks, MCP y subagents que se intercambian mensajes, y con el prefijo `&` pasa la sesión a un agente en la nube. Acepta también modelos de terceros, entre ellos Claude, pero no en los planes más bajos. El repositorio público de la antigua CLI Grok (Apache 2.0) está parado desde el 29 de septiembre de 2026.

- **Amp (Amp Inc.)**: nacido dentro de Sourcegraph, es una empresa independiente desde diciembre de 2025. Usa modelos de varios laboratorios y tiene una CLI, una interfaz web y apps para escritorio y teléfono. Apuesta por los *orbs*, máquinas en la nube creadas para cada conversación, en las que el agente sigue trabajando con el equipo apagado. El plan básico es gratuito y acepta tus claves API.

- **Cline**: extensión para VS Code y JetBrains, CLI, app de escritorio y un SDK reutilizable (`@cline/sdk`). El código es Apache 2.0, salvo el plugin para JetBrains. El 16 de diciembre de 2026 Replit anunció que lo había adquirido. Las altas en el servicio están cerradas y los créditos ya comprados se pueden usar hasta el 15 de enero de 2027. El código sigue en GitHub, pero antes de adoptarlo espera a saber quién lo mantendrá.

- **Kilo Code (Anaconda)**: extensiones para VS Code y JetBrains y CLI, con licencia MIT y acceso a más de 500 modelos al precio del proveedor. Anaconda lo adquirió en julio de 2026.

**Open source de la comunidad.**

- **goose**: agente genérico con CLI y app de escritorio, open source (Apache 2.0) y multimodelo. Nació en Block y pertenece a la Agentic AI Foundation de la Linux Foundation, la misma que custodia MCP y AGENTS.md. Interesa a quien busca una gobernanza neutral.

- **Pi (Earendil)**: agente de terminal creado por Mario Zechner, con licencia MIT, que llegó a la versión 1.11 el 21 de diciembre de 2026. El núcleo es mínimo, sin subagents ni plan mode. Los añades con extensiones en TypeScript y paquetes, o le pides a Pi que los escriba. Funciona con más de 40 proveedores y con los modelos locales. No tiene un sistema de permisos y no pide confirmación antes de cada comando: para aislarlo hace falta un contenedor o una VM.

- **Crush (Charm)**: agente de terminal con una TUI muy cuidada, sesiones múltiples, LSP y MCP. Funciona con los principales proveedores y con los modelos locales. Llegó a la versión 1.0 el 10 de diciembre de 2026. La licencia FSL-1.1-MIT no es open source en sentido estricto: cada versión pasa a ser MIT al cabo de dos años.

- **Warp**: terminal convertido en «entorno de desarrollo agéntico». El cliente es open source desde abril de 2026 (AGPL v3, con el framework de UI bajo MIT). Puede alojar agentes de terceros como Claude Code y Codex. Desde agosto de 2026 su agente existe también como CLI independiente, que funciona en cualquier terminal.

- **Aider**: el pionero del pair programming de terminal, Apache 2.0, con mapa del repositorio y commits de Git automáticos. La última versión en PyPI es de febrero de 2026 (0.86.2) y el último commit, de mayo de 2026: el proyecto parece parado.

**Laboratorios de investigación y fabricantes de modelos.**

- **Qwen Code (Alibaba)**: nacido como fork de Gemini CLI y desarrollado después de forma autónoma, licencia Apache 2.0. Está pensado para los modelos Qwen, pero acepta las API de OpenAI, Anthropic y Gemini y los modelos locales. La versión 1.0 está en pruebas.

- **Mistral Vibe**: CLI open source (Apache 2.0) de la francesa Mistral, publicada en diciembre de 2025 junto con el modelo Devstral 2.

- **DeepSeek Harness (`dsh`)**: el harness de DeepSeek, licencia MIT, en TypeScript. Cada parte, ciclo agéntico incluido, es un plugin sustituible (lo usamos como ejemplo en la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente)). Se inicia con `npx @deepseek-ai/dsh web`, que abre una interfaz web local. Está en *developer preview*, con cambios incompatibles anunciados. La nota de seguridad dice que no ha pasado auditorías y recomienda una máquina virtual desechable o un contenedor. Es más para estudiarlo que para usarlo a diario.

Junto a las herramientas está la investigación. **Harness²** de Google Research (Apache 2.0, Python) es un framework que mejora automáticamente el harness de un agente. Trabaja sobre ocho componentes, como system prompt, skills y plugins, sin modificar los pesos del modelo, y usa OpenCode o Codex como ejecutores. El README precisa que no es un producto oficial de Google.

También hay quien ha cerrado. **Roo Code**, fork de Cline, se apagó el 15 de mayo de 2026, con el repositorio archivado. Como alternativas el equipo indicaba Cline, hoy en manos de Replit, y Zoo Code, un fork de la comunidad. Es el riesgo de atarse a un solo harness.

Antes de adoptar una de estas herramientas, comprueba la licencia, los modelos compatibles y el estado del proyecto en el sitio del fabricante.

### 16.7 Cómo elegir

No hay un ganador, entre otras cosas porque una buena parte del resultado la pone el modelo ([sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente)). Los tres harness se parecen cada vez más: mismos estándares, mismos nombres de eventos, comandos para importarse unos a otros. Las diferencias de funciones pueden desaparecer en la próxima release: razona sobre las estructurales.

**Cuándo otro harness conviene más que Claude Code.**

- **Quieres o debes usar modelos que no son de Anthropic.** Claude Code no los admite. Para un modelo de OpenAI elige Codex. Si quieres cambiar de modelo libremente, o usar modelos abiertos, elige OpenCode.
- **Necesitas un harness open source.** Si tienes que inspeccionarlo, modificarlo o distribuirlo dentro de un producto, Claude Code queda descartado de entrada. Codex CLI y OpenCode, no.
- **Restricciones de datos o de red.** Si el código no debe salir de la red de la empresa, necesitas un harness abierto con un modelo local: OpenCode, o bien Codex con `--oss`. Eso sí, evalúa en tu tarea cuánto pierde un modelo local frente a uno de frontera.
- **Restricciones de proveedor.** Si la empresa ya usa ChatGPT, el coste adicional de Codex puede ser cero. Vale también lo contrario: con un contrato con AWS, Google Cloud o Azure, Claude Code vía Bedrock, Google Cloud o Foundry evita un proveedor más.
- **Sandbox ya activa, o Windows nativo.** Codex la enciende solo, también en Windows. En Claude Code la activas tú, y en Windows necesitas WSL2.

**Cuándo Claude Code sigue siendo la elección más sólida.** Cuando ya usas los modelos Claude y necesitas hooks, plugins y subagents maduros y bien documentados. O cuando trabajas en terminal, IDE y web con la misma configuración. Y es la herramienta para la que este libro te ha preparado.

**Usar más de uno es normal.** Puedes tener uno para el trabajo diario y un segundo para una code review con otro modelo. El segundo ayuda también a entender si un problema depende del modelo o del harness. El coste real es mantener dos configuraciones.

**Instrucciones portables: `AGENTS.md` y `CLAUDE.md`.** `AGENTS.md` es el archivo de instrucciones de Codex y de OpenCode. Desde la v2.1.277 lo lee también Claude Code, pero con reglas distintas:

- Claude Code, por defecto, lee `AGENTS.md` **solo cuando no encuentra ningún `CLAUDE.md`** en el directorio de trabajo o por encima de él. Una opción permite leer los dos. No lee `AGENTS.override.md` ni la carpeta `.agents/`. Si tienes ambos archivos, la documentación recomienda importar `@AGENTS.md` dentro de `CLAUDE.md` ([sección 7.5](07-memoria.md#importar-archivos-con-la-sintaxis-path)). En Windows desaconseja el enlace simbólico entre los dos.
- Codex concatena los `AGENTS.md` desde la raíz del repositorio hasta el directorio actual, como hemos visto en la 16.3.
- OpenCode lee `AGENTS.md` y, en las carpetas donde falta, recurre a `CLAUDE.md`.

Con varios harness en el mismo repositorio, pon en `AGENTS.md` las instrucciones compartidas: stack, comandos, convenciones, reglas inviolables. Después escribe un `CLAUDE.md` breve, que importa `@AGENTS.md`. Añade solo lo que afecta a Claude Code, por ejemplo las skills, los hooks o los subagents del proyecto.

Lo mismo vale para las skills. Codex sigue el estándar abierto Agent Skills, OpenCode usa el mismo formato `SKILL.md` y lee también `.claude/skills`. Una skill bien escrita tiene, por tanto, buenas probabilidades de funcionar en otros harness. No está garantizado: los campos del frontmatter y las formas de invocarla no coinciden del todo. Y una skill que llama a herramientas específicas de un harness no funciona en los demás.

**La lección operativa.** Elige el harness como elegirías un sistema de build: en función de modelos, licencia, datos, plataforma y contratos. Pruébalo en tus tareas reales, con el modelo que vas a usar de verdad. Desconfía de las comparaciones que no dicen qué modelo y qué nivel de razonamiento han usado. E invierte en lo que sobrevive al cambio de herramienta: instrucciones versionadas, tests que hacen de guardarraíl ([sección 9.7](09-seguridad.md#97-los-tests-como-guardarraíl-de-corrección)), servidores MCP que cualquier harness puede usar.

---

> ← [15. Workflows avanzados y consejos](15-workflows-avanzados.md) | [Índice](README.md) | [17. Conclusiones: por qué la CLI y no solo el chat](17-conclusiones.md) →
