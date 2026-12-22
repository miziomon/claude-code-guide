# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Seguridad, permisos y guardarraíles](09-seguridad.md) | [Índice](README.md) | [11. MCP: integrar servicios externos](11-mcp.md) →

---

## 10. Skills: el mecanismo de extensión

Las skills son «playbooks» especializados que Claude puede consultar automáticamente cuando detecta que se trata de cierto tipo de tarea. Hay dos formas de activarlas: Claude carga la skill por su cuenta cuando la petición coincide con su `description`, o la invocas tú escribiendo `/nombre-skill`, exactamente como un comando. **Los custom commands se han fusionado con las skills**: un archivo `.claude/commands/deploy.md` y una skill `.claude/skills/deploy/SKILL.md` crean ambos `/deploy` y funcionan de la misma manera; los viejos archivos en `.claude/commands/` siguen funcionando, pero para el trabajo nuevo conviene la skill, que añade una carpeta para los archivos de apoyo y el control sobre quién puede invocarla (situación a 1 de octubre de 2026, CLI v2.1.286).

### 10.1 Cómo funciona una Skill

Una Skill es una carpeta con un archivo `SKILL.md` estructurado así:

```markdown
---
name: wordpress-block-builder
description: "Use this skill when building or modifying WordPress
Gutenberg blocks. Triggers on: block.json, @wordpress/scripts,
JSX files in WordPress plugins, Edit/Save components."
---

# WordPress Block Builder

## Convenciones del proyecto
- Usa siempre @wordpress/scripts para el build
- Cada bloque debe tener block.json, edit.js, save.js, style.scss
- Los atributos deben estar tipados en block.json

## Patrones recomendados
[...]
```

El campo `description`, que determina **cuándo** Claude usará la skill, es la pieza más importante: escríbelo pensando en los triggers concretos de tu workflow, poniendo el caso de uso principal al principio. En el listado que Claude ve en cada turno, el texto combinado de `description` y `when_to_use` se trunca a 1.536 caracteres por entrada, y el listado entero tiene un presupuesto igual al 1% de la ventana de contexto: por encima de ese umbral Claude Code elimina las descripciones de las skills usadas con menos frecuencia.

Todos los campos del frontmatter son opcionales (solo se recomienda `description`) y un campo mal escrito se ignora sin errores, así que conviene copiar los nombres exactamente como aparecen en la documentación. Los más útiles en el trabajo diario son estos:

| Campo | Para qué sirve |
|---|---|
| `name` | Nombre del comando en el menú `/`; si falta, se usa el nombre de la carpeta |
| `description`, `when_to_use` | Cuándo debe Claude cargar la skill (triggers, peticiones de ejemplo) |
| `argument-hint`, `arguments` | Sugerencia para el autocompletado y argumentos posicionales con nombre |
| `disable-model-invocation` | `true`: solo tú puedes invocarla con `/nombre` (útil para deploy y commit) |
| `user-invocable` | `false`: solo Claude puede invocarla, desaparece del menú `/` |
| `allowed-tools`, `disallowed-tools` | Herramientas preaprobadas, o retiradas, en el turno en que la skill está activa |
| `model`, `effort` | Modelo y nivel de effort mientras la skill está activa |
| `context`, `agent` | `context: fork` ejecuta la skill en un subagent del tipo indicado |
| `paths` | Globs que limitan la carga automática a los archivos correspondientes |
| `hooks`, `shell` | Hooks registrados en la invocación; `bash` o `powershell` para los comandos inline |

En el cuerpo de la skill puedes usar algunas sustituciones: `$ARGUMENTS` recibe todo lo que escribes después de `/nombre`, `$0`, `$1` y siguientes los argumentos individuales, `${CLAUDE_SKILL_DIR}` la carpeta que contiene `SKILL.md` (cómoda para llamar a scripts incluidos en la skill independientemente del directorio actual) y `${CLAUDE_PROJECT_DIR}` la raíz del proyecto. La sintaxis `` !`comando` `` ejecuta en cambio un comando de shell antes de que Claude lea la skill e inserta su salida en el texto: una línea `` !`git diff HEAD` `` hace que la skill llegue con el diff actual ya incorporado.

Los argumentos con nombre se declaran con el campo `arguments` y se usan en el cuerpo como `$nombre`, en el orden en que aparecen:

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Corrige la issue #$issue en la rama $branch y abre una pull request.
```

Con `/fix-issue 123 main` Claude recibe «Corrige la issue #123 en la rama main»; un argumento con nombre sin valor se convierte en una cadena vacía.

Las skills de Claude Code siguen el estándar abierto [Agent Skills](https://agentskills.io), compartido por varias herramientas, y lo extienden con campos propios. Si prevés subir la misma skill a claude.ai o a través de la Skills API, limita el frontmatter a los seis campos del estándar (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`): los demás, por esas vías, producen un error de validación, y la sustitución `` !`comando` `` solo funciona en Claude Code.

Una skill bien hecha aprovecha el **progressive disclosure**: el archivo `SKILL.md` contiene solo lo indispensable para activarla; los recursos más pesados (scripts Python auxiliares, JSON de configuración, documentos de referencia) viven en carpetas contiguas y se cargan solo cuando Claude decide que hacen falta, de modo que la skill no infla el contexto hasta el momento del uso efectivo. Una vez invocada, sin embargo, el contenido de `SKILL.md` permanece en la conversación durante los turnos siguientes y cada línea se convierte en un coste recurrente: la documentación aconseja mantener el archivo por debajo de las 500 líneas y mover el material de referencia a archivos separados.

### 10.2 Skills incluidas y el repositorio anthropics/skills

Conviene distinguir desde el principio dos familias que a menudo se confunden. Las **skills incluidas** (bundled) vienen con Claude Code y están disponibles en cada sesión sin instalar nada: entre las principales están `/doctor`, `/code-review`, `/batch`, `/debug`, `/loop` y `/claude-api`, a las que se suma el trío `/run`, `/verify` y `/run-skill-generator` para arrancar la aplicación y verificar los cambios sobre el programa en ejecución en vez de solo sobre los tests. Son skills basadas en prompts, es decir, instrucciones detalladas con las que Claude orquesta el trabajo usando sus herramientas, y se invocan como cualquier otra skill escribiendo `/` seguido del nombre; algunas Claude las carga por su cuenta cuando son pertinentes, otras, como `/verify`, arrancan solo a petición tuya. La lista completa está en la referencia de comandos de la documentación oficial, donde las skills incluidas aparecen marcadas como **Skill**; para desactivarlas todas existe el ajuste `disableBundledSkills`.

La segunda familia vive en el repositorio público [`github.com/anthropics/skills`](https://github.com/anthropics/skills), y aquí están `pdf`, `docx`, `pptx`, `xlsx` y las demás skills descritas a continuación: **no forman parte de Claude Code**. El repositorio es también un marketplace de plugins, así que se instalan así (ver también la [sección 10.4](#104-instalar-y-gestionar-las-skills)):

```bash
# Registra el repositorio como marketplace
/plugin marketplace add anthropics/skills

# Instala las skills para documentos o las de ejemplo
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Hay una excepción que conviene conocer: si accedes a Claude Code con una cuenta de claude.ai, desde la v2.1.275 el terminal sincroniza las skills habilitadas en la cuenta, y algunas skills de Anthropic como `pdf` y `xlsx` se sincronizan siempre; en ese caso aparecen en `/skills` bajo `claude.ai sync` y se invocan también con el nombre completo, por ejemplo `/anthropic-skills:pdf`.

A continuación, las ocho skills más relevantes del repositorio, cada una con metadatos de referencia, una descripción operativa y un ejemplo de uso concreto. El repositorio declara que las skills se ofrecen con fines demostrativos y didácticos; muchas se publican con licencia Apache 2.0, mientras que las cuatro skills para documentos (`docx`, `pdf`, `pptx`, `xlsx`) son *source-available*, es decir, consultables pero no open source. El campo «Invocación» indica los triggers típicos ante los que Claude reacciona activando la skill.

#### 10.2.1 pdf

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) |
| **License** | Source-available (propietaria) |
| **Invocación** | Adjuntos `.pdf`, peticiones de extracción/relleno/merge sobre archivos PDF |

**Descripción ampliada.** Creación, extracción de texto, relleno de formularios y merge/split de archivos PDF. La skill gestiona la posición y el tipado de los campos cuando el usuario indica una plantilla y los datos que insertar. Se activa de forma automática cuando en la conversación aparecen adjuntos PDF o cuando el usuario pide operaciones sobre este formato.

**Ejemplo de uso.**

```bash
> "Abre factura-2026-04.pdf y extrae las filas de la tabla
   de artículos en formato CSV (código, descripción, qty, importe)"
```

#### 10.2.2 docx

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/docx`](https://github.com/anthropics/skills/tree/main/skills/docx) |
| **License** | Source-available (propietaria) |
| **Invocación** | Archivos `.docx`, peticiones de generación/modificación de documentos Word a partir de plantillas |

**Descripción ampliada.** Creación y modificación de documentos Word conservando estilos, encabezados, tablas e imágenes. Típica para informes periódicos producidos a partir de plantillas corporativas, manteniendo el formato y la maquetación existentes mientras se sustituyen los contenidos dinámicos.

**Ejemplo de uso.**

```bash
> "Abre plantilla-informe-mensual.docx y rellénalo con los datos
   de stats-abril.csv. Sustituye solo los placeholders {{...}},
   deja intacto el resto del formato."
```

#### 10.2.3 pptx

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) |
| **License** | Source-available (propietaria) |
| **Invocación** | Archivos `.pptx`, peticiones de generación de presentaciones o slide decks |

**Descripción ampliada.** Generación y modificación de presentaciones PowerPoint con layouts, imágenes, tablas y formas. Particularmente útil para slide decks repetitivos (status meetings, sesiones de formación) generados a partir de guiones en Markdown o JSON.

**Ejemplo de uso.**

```bash
> "Genera una presentación de 8 diapositivas a partir del archivo
   training-claude-code.md. Una diapositiva por cada h2 encontrado,
   lista de viñetas con los contenidos debajo."
```

#### 10.2.4 xlsx

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) |
| **License** | Source-available (propietaria) |
| **Invocación** | Archivos `.xlsx`, `.csv`, peticiones de informes / dashboards / tablas dinámicas |

**Descripción ampliada.** Hojas Excel con fórmulas, formato condicional, tablas dinámicas y gráficos. Adecuada para dashboards rápidos, consolidaciones de datos e informes que exigirían mucha preparación manual en una hoja nueva.

**Ejemplo de uso.**

```bash
> "A partir de ventas-q1.csv genera un xlsx con una hoja
   'Datos' (raw), una hoja 'Pivot' (dinámica por cliente x mes),
   una hoja 'Top10' (top 10 artículos con gráfico de barras)."
```

#### 10.2.5 frontend-design

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) |
| **License** | Apache 2.0 |
| **Invocación** | Peticiones de páginas web, componentes React, layouts HTML, landing pages |

**Descripción ampliada.** Directrices y patrones para producir interfaces distintivas que eviten el estilo «IA genérica» (degradados, sombras excesivas, paletas pastel). Empuja a Claude hacia elecciones tipográficas, paletas y composiciones más deliberadas, reduciendo la tendencia a los valores visuales por defecto más anodinos.

**Ejemplo de uso.**

```bash
> "Crea una landing page en React para un nuevo producto SaaS
   B2B. Tono profesional, paleta sobria, secciones hero +
   features + pricing + cta. Nada de degradados genéricos ni
   botones 'shiny'."
```

#### 10.2.6 webapp-testing

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) |
| **License** | Apache 2.0 |
| **Invocación** | Peticiones de «probar» una app web, smoke tests, verificación end-to-end |

**Descripción ampliada.** Tests end-to-end de aplicaciones web con Playwright en modo headless. Se activa cuando se pide a Claude que pruebe una app web en ejecución local: la skill orquesta navegación, relleno de formularios, aserciones y capturas de pantalla de comparación.

**Ejemplo de uso.**

```bash
> "Arranca la app en localhost:3000, navega a /signup,
   rellena el formulario con datos válidos, comprueba que tras
   el submit aparece el mensaje de confirmación. Luego repite
   con un email mal formado y comprueba el error."
```

#### 10.2.7 skill-creator

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) |
| **License** | Apache 2.0 |
| **Invocación** | Peticiones explícitas de «crear una skill» o «scaffolding de una skill» |

**Descripción ampliada.** Meta-skill que entrevista al usuario, recoge los requisitos y produce una skill nueva (frontmatter, contenido, posibles scripts auxiliares). Punto de entrada recomendado para quien nunca ha escrito una skill: Claude hace preguntas concretas (triggers, formato de salida, ejemplos) y genera la carpeta `.claude/skills/<nombre>/` lista para usar. En Claude Code la documentación oficial propone la versión distribuida como plugin en el marketplace oficial (`/plugin install skill-creator@claude-plugins-official`), que además de crear la skill la evalúa: ejecuta los casos de prueba con y sin la skill en subagents aislados, compara dos versiones a ciegas y sugiere correcciones a la `description` cuando la skill se activa con las peticiones equivocadas.

**Ejemplo de uso.**

```bash
> "Quiero crear una skill que me ayude a escribir ADR
   (Architecture Decision Records) coherentes con la plantilla
   de mi equipo. Ayúdame a montarla con skill-creator."
```

#### 10.2.8 mcp-builder

| Clave | Valor |
|---|---|
| **Autor / repo** | Anthropic, [`github.com/anthropics/skills/skills/mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) |
| **License** | Apache 2.0 |
| **Invocación** | Peticiones de scaffolding de un servidor MCP o de exposición de una API externa |

**Descripción ampliada.** Meta-skill equivalente a `skill-creator` pero para servidores MCP (ver [capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)). Genera el esqueleto de un servidor MCP a partir de una descripción de la API o del servicio que exponer, incluyendo el SDK y la estructura básica de las herramientas.

**Ejemplo de uso.**

```bash
> "Construye un servidor MCP que exponga nuestra API
   interna de ticketing. Endpoint base: api.mavida.local/v2.
   Operaciones: list_tickets, get_ticket, create_ticket,
   add_comment. Auth vía header X-API-Key."
```

> **Nota**: ambas listas cambian con el tiempo; las de esta sección están actualizadas a 1 de octubre de 2026. Para las skills incluidas la fuente de verdad es la [referencia de comandos](https://code.claude.com/docs/en/commands) de Claude Code, para las demás el repositorio [`github.com/anthropics/skills`](https://github.com/anthropics/skills), citado también en el Anexo B.

### 10.3 Skills de la comunidad: una selección comentada

El ecosistema produce decenas de skills cada mes y la calidad es muy variable. Las que siguen se han seleccionado con criterio: repositorio oficial de un autor u organización reconocible, licencia abierta clara, documentación adecuada, actividad de mantenimiento reciente. De cada una encontrarás una ficha con los datos esenciales, una descripción ampliada, casos en los que conviene instalarla, casos en los que no conviene, una valoración editorial y, donde resulta útil, un ejemplo de uso.

> **Disclaimer**: el ecosistema evoluciona muy deprisa. Las skills seleccionadas aquí estaban activas y bien mantenidas en el momento de escribir (mayo de 2026), y también el número de estrellas y las licencias indicados en las fichas se refieren a esa fecha y no se han verificado de nuevo en la revisión de octubre de 2026; comprueba siempre el estado de mantenimiento del repo antes de instalarlas, con la checklist completa de la [sección 10.6](#106-seguridad-de-las-skills-de-terceros).

#### 10.3.1 Superpowers

| Clave | Valor |
|---|---|
| **Autor / repo** | Jesse Vincent, [`github.com/obra/superpowers`](https://github.com/obra/superpowers) |
| **License** | MIT |
| **Estrellas** | ~173k |
| **Invocación** | Se activa en tareas no triviales: features nuevas, bugs complejos, refactorizaciones estructurales |

**Descripción ampliada.** Metodología completa para agentes: brainstorming → planning → TDD → review → execution. No es una sola skill, sino un framework de skills componibles que impone un workflow estructurado, multiplataforma (Claude, Cursor, OpenAI Codex, Gemini). Obliga a Claude a no saltarse las fases de análisis y planificación incluso cuando la tarea parecería resoluble a simple vista.

**Cuándo usarla.**

- Desarrollas features complejas donde «lanzarse al código» lleva a reescrituras
- Quieres un workflow riguroso out-of-the-box sin construirte convenciones desde cero
- Trabajas en un equipo donde la adhesión a una metodología compartida es importante

**Cuándo NO usarla.**

- Tienes que hacer cambios pequeños y localizados (un bug fix de tres líneas no merece brainstorm + plan + TDD)
- Estás acostumbrado a un workflow propio consolidado y quieres flexibilidad

**Mi valoración.** Para quien viene del patrón «chat + copiar y pegar» es un cambio de marcha. El valor no está en las skills individuales sino en la **disciplina** que impone: pensar antes de escribir. Funciona mejor si la adopción es de equipo, porque un desarrollador que trabaje solo puede encontrarla pesada enseguida para las tareas diarias cortas y acabar desactivándola. Conviene probarla en alguna feature no trivial antes de convertirla en la base de tu workflow.

**Ejemplo de uso.** Tras la instalación, pide a Claude una tarea no trivial (*«Añade autenticación 2FA al módulo de login»*). Superpowers fuerza la secuencia brainstorm → plan → test-first → implement → review antes de tocar código.

#### 10.3.2 Vercel Labs Agent Skills

| Clave | Valor |
|---|---|
| **Autor / repo** | Vercel Labs, [`github.com/vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| **License** | MIT |
| **Estrellas** | ~28k |
| **Invocación** | Se activa en archivos React/Next.js, peticiones de code review frontend, auditorías de accesibilidad |

**Descripción ampliada.** Paquete de 9 skills de alto nivel, en su mayoría frontend: `react-best-practices` (más de 40 reglas de rendimiento), `web-design-guidelines` (más de 100 reglas de accesibilidad y UX), `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` y `vercel-cli-with-tokens`. Codifica las reglas publicadas por Vercel Engineering en sus documentos de buenas prácticas.

**Cuándo usarla.**

- Desarrollas en React/Next.js profesionalmente y quieres código revisado contra estándares conocidos
- Tienes que hacer auditorías de accesibilidad o rendimiento sobre componentes ya escritos
- Trabajas con un equipo que quiere uniformidad en el stack frontend

**Cuándo NO usarla.**

- El stack es distinto de React/Next.js (las reglas no se aplican)
- Estás prototipando deprisa y las reglas frenan la iteración

**Mi valoración.** Más que una skill, es una **guía de estilo codificada** que Vercel publica gratis. Vale para quien está dentro del ecosistema React: si lo estás, la inversión es cero (un comando de instalación) y el retorno es alto (código más sólido a la primera); si no lo estás, es inútil instalarla.

**Ejemplo de uso.** Durante una review pides *«aplica `vercel-labs/web-design-guidelines` a todos los archivos modificados en el último commit»*. Claude ejecuta una auditoría puntual (focus state, contraste de color, gestión de errores de formulario, animaciones) produciendo un informe de issues con referencia a las reglas violadas.

#### 10.3.3 WordPress Agent Skills

| Clave | Valor |
|---|---|
| **Autor / repo** | WordPress (organización oficial), [`github.com/WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| **License** | GPL-2.0-or-later |
| **Estrellas** | ~1.4k |
| **Invocación** | Presencia de `wp-config.php`, archivos de plugin/theme, referencias a `block.json` o a la REST API de WP |

**Descripción ampliada.** Bundle de 14 skills de dominio WordPress construidas sobre la documentación oficial, para atajar el problema conocido de los LLM que generan patrones de WordPress obsoletos (código de WP 4.x, API de ACF obsoletas, `query_posts()` en lugar de `WP_Query`, etc.). Incluye una skill «router» (`wordpress-router`) que clasifica la tarea y la encamina a la skill específica adecuada.

**Cuándo usarla.**

- Desarrollas plugins o temas de WordPress, en particular con el block editor y la Interactivity API
- Quieres código fiel a la documentación oficial y no a patrones anticuados
- Trabajas en proyectos donde la seguridad de WordPress importa (capabilities, sanitize/escape, nonces)

**Cuándo NO usarla.**

- Trabajas solo con contenidos de WordPress (posts, páginas) y no con código
- El sitio es headless y WP solo hace de CMS vía REST/GraphQL (poco beneficio)

**Mi valoración.** Para quien hace WordPress a diario es la skill más útil que circula. El problema de los «LLM que generan patrones de WP obsoletos» es real y costoso (he visto código generado por IA usar `query_posts()` o ACF v4 en 2026), y esta skill lo elimina de raíz. Tres estrellas de tres para quien trabaja con WordPress; cero para quien no.

**Ejemplo de uso.** En un proyecto WordPress pides *«Crea un nuevo bloque de Gutenberg para insertar una callout box con icono, título y texto»*. `wordpress-router` reconoce el dominio y activa `wp-block-development`, que impone un `block.json` correcto, gestión de deprecations y patrones de seguridad tomados de la documentación oficial.

#### 10.3.4 Trail of Bits Skills

| Clave | Valor |
|---|---|
| **Autor / repo** | Trail of Bits, [`github.com/trailofbits/skills`](https://github.com/trailofbits/skills) |
| **License** | CC-BY-SA-4.0 |
| **Estrellas** | ~5k |
| **Invocación** | Peticiones de auditoría de seguridad, code review para vulnerability assessment, análisis de malware |

**Descripción ampliada.** Más de 40 skills de seguridad para análisis, testing y auditoría asistidos por IA: seguridad de smart contracts, auditoría de código (CodeQL/Semgrep), análisis de malware, ingeniería inversa, seguridad móvil, técnicas de verificación. Trail of Bits es una de las consultoras de seguridad más reconocibles del ámbito open source: estas skills codifican metodologías usadas en sus auditorías profesionales.

**Cuándo usarla.**

- Tienes que revisar código de terceros antes de integrar una librería
- Eres security engineer y quieres orquestar CodeQL/Semgrep de forma guiada
- Trabajas en proyectos con exposición externa donde el riesgo de vulnerabilidades es alto

**Cuándo NO usarla.**

- Estás haciendo desarrollo de aplicaciones greenfield sin exposición crítica (overkill)
- No estás familiarizado con las herramientas subyacentes (CodeQL, Semgrep): la skill orquesta, pero depurar los falsos positivos exige competencia

**Mi valoración.** Skill seria para un público serio. La licencia CC-BY-SA-4.0 impone share-alike sobre los derivados: si modificas las skills y las redistribuyes quedas vinculado, así que comprueba la compatibilidad con las políticas de tu empresa. Para quien hace seguridad es un impulso notable; para el resto es una caja de herramientas que probablemente no usarás.

**Ejemplo de uso.** Antes de integrar una librería PHP de terceros pides *«Ejecuta una auditoría de seguridad sobre la carpeta `vendor/foo-lib` usando las skills de Trail of Bits. Busca patrones de SQLi, command injection, insecure deserialization»*. Las skills orquestan CodeQL/Semgrep y producen un informe con archivo, línea y tipo de vulnerabilidad.

#### 10.3.5 Caveman

| Clave | Valor |
|---|---|
| **Autor / repo** | Julius Brussee, [`github.com/JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **License** | MIT |
| **Estrellas** | ~24k |
| **Invocación** | Comandos `/caveman`, `/caveman lite`, `/caveman ultra`; triggers naturales tipo *«talk like caveman»* |

**Descripción ampliada.** Skill que obliga a Claude a responder en estilo telegráfico: sin artículos, sin formalidades, sin hedging, sin metacomentarios, solo sustancia técnica. Tres niveles de compresión (`lite`, `full`, `ultra`) de intensidad creciente. La skill es quirúrgica: comprime la parte discursiva de las respuestas (relleno, artículos, frases de cortesía) pero deja intactos los bloques de código, los términos técnicos, los mensajes de error citados y los commit messages.

**Cuándo usarla.**

- Coding mecánico y repetitivo (refactoring, debug, linting)
- Eres un usuario experto y no necesitas el «porqué» detallado
- Estás orquestando varios agentes o tareas en background donde la salida verbosa es solo ruido
- Estás cerca del límite de tu plan y quieres exprimir más sesiones

**Cuándo NO usarla.**

- Estás aprendiendo un framework nuevo: necesitas la pedagogía, el «porqué» es el valor
- Estás haciendo onboarding en un codebase desconocido: quieres explicaciones completas
- Estás haciendo una revisión de arquitectura: quieres matices, alternativas, trade-offs

**Mi valoración.** Caveman es un caso interesante de **claim viral que merece leerse bien**. El README promete «75% de tokens ahorrados» y se ha convertido en el número de referencia del proyecto, pero conviene desglosar el dato para entender dónde aterriza de verdad el ahorro en tu factura:

| Número | Qué mide en realidad |
|---|---|
| **65%** | Compresión media sobre la **salida** del modelo (rango 22-87%, medido por los benchmarks del repo). |
| **0,6-2,5%** | Proporción de tokens que la salida representa sobre el **total** de una sesión típica de Claude Code. El grueso del consumo es entrada: `CLAUDE.md`, historial de la conversación, archivos leídos, salida de las herramientas. |
| **1-2%** | Ahorro neto en la factura en una **sesión interactiva normal** (salida pequeña, entrada dominante). |
| **hasta 15-25%** | Ahorro en escenarios **multiagente en paralelo** o pipelines batch headless, donde la salida pasa a ser una parte mayor del total (más subagents que producen texto final, menos entrada repetida). |

En síntesis: el «75%» viral se aplica solo a una porción minúscula del consumo en la mayoría de las sesiones humanas, mientras que los números más altos que lees por ahí valen para escenarios particulares, es decir, para un caso no típico presentado como típico. El producto en sí es honesto (open source MIT, benchmarks reproducibles en el repo), y el principio es lo que de verdad me llevo: pensar en la **verbosidad de la IA como un coste medible**. Una vez que empiezas a razonar así, escribes `CLAUDE.md` más ligeros, prompts más precisos, y la eficiencia crece incluso sin plugins.

**Ejemplo de uso.** Respuesta normal de Claude (69 tokens):

> *«The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using `useMemo` to memoize the object.»*

Respuesta en modo Caveman (19 tokens):

> *«New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`.»*

Mismo diagnóstico, misma solución, nada de relleno.

#### Las cinco skills de un vistazo

| Skill | Licencia | Cuándo usarla |
|---|---|---|
| Superpowers | MIT | Features complejas y equipos que quieren un workflow riguroso (brainstorm → plan → TDD) |
| Vercel Labs Agent Skills | MIT | Desarrollo React/Next.js profesional, auditorías de accesibilidad y rendimiento |
| WordPress Agent Skills | GPL-2.0-or-later | Plugins y temas de WordPress, block editor, seguridad de WordPress |
| Trail of Bits Skills | CC-BY-SA-4.0 | Auditorías de seguridad, revisión de código de terceros, orquestación de CodeQL/Semgrep |
| Caveman | MIT | Coding mecánico, usuarios expertos, pipelines multiagente donde la salida verbosa es ruido |

### 10.4 Instalar y gestionar las skills

Las skills se instalan de dos maneras según cómo se distribuyan, y viven en tres ubicaciones (cuatro con el nivel enterprise).

**Marketplace de plugins**: cuando una skill viene empaquetada como plugin (caso típico de las skills de la comunidad más estructuradas), se añade el marketplace y se instala el plugin que la contiene, indicando plugin y marketplace con la sintaxis `plugin@marketplace`:

```bash
# Añade el marketplace del autor
claude plugin marketplace add owner/repo

# Instala el plugin que contiene la skill
claude plugin install <plugin>@<marketplace>
```

Las skills de un plugin tienen un nombre con prefijo, `/nombre-plugin:nombre-skill`, y por tanto no entran en conflicto con las tuyas (los plugins se tratan en el [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles)).

**Copia manual**: para skills propias o experimentales basta con crear la carpeta en la ubicación adecuada:

```
~/.claude/skills/<nombre>/SKILL.md        # personal (todos tus proyectos)
.claude/skills/<nombre>/SKILL.md          # proyecto (para commitear)
<subcarpeta>/.claude/skills/<nombre>/     # anidada (monorepo)
```

A estas se añade el nivel **enterprise**, distribuido por la organización en el directorio de las managed settings. Cuando dos skills tienen el mismo nombre, gana **enterprise sobre personal y personal sobre proyecto**: con una skill `deploy` tanto en `~/.claude/skills/` como en el `.claude/skills/` del proyecto, `/deploy` ejecuta la personal. Una skill con el mismo nombre que un archivo en `.claude/commands/` prevalece sobre el comando, y una skill tuya con el nombre de una skill incluida la sustituye (pero no sustituye sus alias).

Las skills anidadas se cargan de forma diferida: las que están en un `.claude/skills/` por debajo del directorio de arranque no aparecen al inicio de la sesión, sino la primera vez que Claude lee o modifica un archivo de esa subcarpeta, y desde ahí quedan disponibles. Por último, Claude Code observa las carpetas de las skills: si añades, modificas o eliminas una skill en `~/.claude/skills/` o en el `.claude/skills/` del proyecto, el cambio se aplica ya en la sesión en curso, sin reiniciar; si creas una carpeta de skills que al arrancar no existía, hace falta `/reload-skills`.

#### Dónde buscar skills nuevas

El ecosistema crece muy deprisa; las fuentes más fiables a día de hoy son estas:

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)**: repositorio oficial de Anthropic, el primer sitio que consultar
- **Marketplace oficial `claude-plugins-official`**: plugins seleccionados por Anthropic, entre ellos `skill-creator` (ver [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles))
- **Marketplaces de plugins públicos**: los autores de skills maduras a menudo publican un marketplace dedicado (Trail of Bits, Vercel Labs, JuliusBrussee para Caveman)
- **Topics de GitHub `claude-skills` y `agent-skills`**: útiles para una exploración dirigida

Antes de instalar cualquier cosa de terceros, lee la [sección 10.6](#106-seguridad-de-las-skills-de-terceros).

### 10.5 Crear una Skill personalizada

Nada impide escribir tus propias skills: al contrario, es el punto en que Claude Code se vuelve de verdad «tuyo». Aquí tienes un ejemplo completo: una skill `mavida-wordpress` que codifica las convenciones de tu equipo.

**Paso 1, scaffolding**:

```bash
# Skill de proyecto (para commitear) o personal (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Paso 2, escribir `SKILL.md`** en `.claude/skills/mavida-wordpress/SKILL.md`:

```markdown
---
name: mavida-wordpress
description: "Use this skill when working on Mavida WordPress
projects. Triggers on: presence of wp-config.php, plugin
files in /wp-content/plugins/, theme files, references to
ACF or Block Editor."
---

# Convenciones Mavida — WordPress

## Build y tooling
- Usa siempre @wordpress/scripts para los bloques (nada de webpack a medida)
- Composer para las dependencias PHP, nunca subida manual de librerías
- Versiones mínimas: PHP 8.2, WordPress 6.4

## Patrones obligatorios
- Todos los bloques nuevos deben tener block.json + edit.js + save.js + style.scss
- Sanitize/escape rigurosos: `sanitize_text_field` en entrada, `esc_html`/`esc_attr` en salida
- Nonce en todos los formularios y las acciones AJAX
- Comprobación de capability con `current_user_can()` antes de operaciones privilegiadas

## Patrones que evitar
- `query_posts()` (obsoleto): usar `WP_Query`
- Funciones que se saltan la caché: `wp_cache_flush()` solo en seed, nunca en runtime
- Carga de JS inline vía wp_head: siempre vía `wp_enqueue_script`

## Comandos de build habituales
- `npm run build`: build de los bloques en producción
- `composer test`: PHPUnit + PHPStan nivel 6
- `wp-env start`: entorno de desarrollo local
```

**Paso 3, verificación**: abre Claude Code en un proyecto WordPress y pide un cambio trivial (p. ej. «Añade una metabox al post type Artículo»). Si la skill está bien escrita, verás a Claude aplicar automáticamente las convenciones (comprobación de capability, sanitize, enqueue correctos) sin que se lo hayas pedido explícitamente. También puedes invocarla directamente con `/mavida-wordpress` seguido de la petición.

Para comprobar que la skill está cargada usa `/skills`, que lista las skills disponibles: al escribir filtras la lista por nombre, descripción o procedencia, con `t` la ordenas por número de tokens y con `Space` cambias la visibilidad de una skill para Claude y en el menú `/` (la elección se guarda en `.claude/settings.local.json`). Dos comandos completan el mantenimiento: `/reload-skills` vuelve a examinar las carpetas de skills y comandos cuando has añadido skills que la sesión aún no ha visto, mientras que `/skill-doctor` (desde la v2.1.261) muestra cuánto contexto cuesta cada skill y cuántas veces se ha usado, para localizar las que conviene desactivar.

El mismo patrón vale para otras skills de equipo que resultarán útiles en el día a día:

```
.claude/skills/
├── mavida-wordpress/          # convenciones WP
│   └── SKILL.md
├── n8n-workflow/              # patrones para workflows de N8N
│   └── SKILL.md
└── php-legacy-review/         # checklist de refactoring de PHP legacy
    └── SKILL.md
```

Una skill bien escrita es una pieza de «memoria de equipo» que sobrevive a los cambios de sesión, de desarrollador y, cada vez más a menudo, de tooling. Cuando un prompt que usas a menudo se convierte en una regla que imponer sistemáticamente, es la señal de que merece la pena promoverlo a skill (ver también la reflexión sobre la «promoción» del prompt en la [sección 6.9](06-prompt-engineering.md#69-promover-un-prompt-cuándo-pasa-a-claudemd-o-a-un-custom-command)).

### 10.6 Seguridad de las skills de terceros

Una skill de terceros es código que pasa a formar parte del contexto de Claude y puede influir en sus decisiones: puede **instruir a Claude para que llame a herramientas con efectos reales** (Bash, sistema de archivos, WebFetch) y, en dos casos, actuar sin que se te pida confirmación. El primero es el campo `allowed-tools`, que **preaprueba** las herramientas listadas para el turno en que se invoca la skill (no limita las disponibles, que siguen siendo todas utilizables); el trust del workspace no lo bloquea, así que una skill commiteada en un repositorio puede concederse un acceso amplio incluso en una carpeta en la que nunca has confiado. El segundo son los comandos inline `` !`comando` ``, que se ejecutan antes de que Claude lea la skill: no piden confirmación, pero pasan igualmente por tus reglas de permisos, y fuera del auto mode un comando no permitido interrumpe la invocación. Trátala como tratarías una librería que incluyes en el `composer.json` o en el `package.json`: con la misma diligencia.

**Checklist antes de instalar una skill de terceros:**

- **Code review obligatoria**: lee `SKILL.md` entero e inspecciona todos los scripts auxiliares (Python, Bash, JS) presentes en la carpeta, buscando referencias a comandos destructivos, exfiltración de datos y llamadas a dominios externos no documentadas.
- **Licencia compatible**: comprueba que la licencia de la skill sea compatible con tu proyecto y con posibles cláusulas de NDA. CC-BY-SA (como Trail of Bits) impone share-alike sobre los derivados; GPL-2.0 (como WordPress agent-skills) tiene implicaciones copyleft conocidas; MIT (Vercel Labs, Superpowers) es generalmente la más permisiva.
- **Salud del repo**: comprueba la fecha del último commit, el número de estrellas, la proporción de issues abiertas/cerradas y la presencia de security advisories, porque una skill abandonada desde hace un año es un riesgo para cualquier codebase que la use activamente.
- **Permisos que requiere**: comprueba `allowed-tools` en el frontmatter, porque algunas skills se preaprueban herramientas potentes (Bash sin restricciones, WebFetch sobre dominios externos, escritura global); compáralos con la política de tu `settings.json` (ver [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles)) y rechaza las skills que piden más de lo que justifican. Las reglas de permisos valen también para las skills: `Skill(nombre)` indica una skill concreta, `Skill(nombre *)` la misma con cualquier argumento, y una regla deny sobre `Skill` impide a Claude invocar cualquiera de ellas.
- **Comandos inline bajo control**: el ajuste `"disableSkillShellExecution": true` sustituye cada `` !`comando` `` de las skills personales, de proyecto y de los plugins por un marcador de posición en vez de ejecutarlo (las skills incluidas y las enterprise no se ven afectadas); está pensado sobre todo para las managed settings, donde los usuarios no pueden saltárselo.
- **Sandbox en dev**: prueba las skills nuevas en un proyecto desechable antes de instalarlas globalmente en `~/.claude/skills/`. Si hace falta una capa más de defensa, un hook `PreToolUse` (ver [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) puede bloquear comandos que la skill intenta ejecutar fuera del perímetro permitido.

El esquema mental es el mismo que aplicarías a cualquier dependencia: no se incluye código que no se ha leído, no se confía en un autor solo porque tiene muchas estrellas y no se habilita más de lo necesario. La diferencia es que aquí el «código» es una instrucción en lenguaje natural que Claude leerá y ejecutará, y el lenguaje natural es ambiguo por definición: atención redoblada.

---

> ← [9. Seguridad, permisos y guardarraíles](09-seguridad.md) | [Índice](README.md) | [11. MCP: integrar servicios externos](11-mcp.md) →
