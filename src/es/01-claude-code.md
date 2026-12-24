# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Introducción](00-introduccion.md) | [Índice](README.md) | [2. Instalación y configuración](02-instalacion.md) →

---

## 1. Qué es Claude Code

Claude Code es la CLI (Command Line Interface) de Anthropic que lleva el modelo Claude al terminal. No es un chat de texto. Es un **agente autónomo**: lee el código del proyecto, ejecuta comandos de shell, modifica archivos y gestiona Git. Con el protocolo MCP (Model Context Protocol) se comunica también con servicios externos.

Un autocompletado en el editor sugiere la línea siguiente del archivo abierto. Claude Code trabaja con el **proyecto** entero: ve el árbol de directorios, abre los archivos que necesita, ejecuta los tests, lanza la build y lee su salida. Por eso puedes confiarle peticiones como estas:

- «Analiza la arquitectura de este proyecto y explícame cómo está organizada la autenticación»
- «Refactoriza el módulo de pagos manteniendo todos los tests en verde»
- «Encuentra la causa raíz de este bug y corrígelo»

El trabajo avanza por **ciclos**. Claude recibe un objetivo, explora el código, formula un plan, ejecuta modificaciones o comandos, observa los resultados y continúa. Toma iniciativas concretas, pero cuánta autonomía concederle lo decides tú.

Las sesiones interactivas arrancan en **auto mode**, en todos los planes y proveedores (desde la v2.1.284). Un segundo modelo, el classifier, revisa las acciones en tu lugar y bloquea las arriesgadas. ¿Prefieres aprobar tú mismo cada modificación y cada comando? Pasa al modo **Manual** con `Shift+Tab`, o arranca con `claude --permission-mode manual`. Los modos y las reglas de permiso están en el [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles).

### 1.1 Una breve historia

Claude Code nace en 2024 como proyecto interno de Anthropic. Los investigadores de la empresa programaban con Claude sobre todo mediante scripts lanzados desde el terminal, en medio de las demás herramientas de desarrollo, y mucho menos desde el chat web. De ahí la idea de convertirlo en un ejecutable oficial.

La primera versión pública sale el 24 de febrero de 2025, junto a Claude 3.7 Sonnet, como *limited research preview*. Sabe dialogar, leer y escribir archivos, ejecutar comandos de shell y gestionar Git. A lo largo de 2025 llegan las funciones que hoy damos por sentadas:

- **Plan Mode** separa la planificación de la acción: revisas el plan antes de que Claude toque los archivos.
- **MCP** conecta servicios externos (GitHub, Slack, bases de datos, navegador) con un protocolo estándar que cualquiera puede implementar.
- Los **hooks** ejecutan automatizaciones ante eventos concretos, por ejemplo antes o después de usar una herramienta, al iniciar la sesión o al enviar un prompt.

La *general availability* llega el 22 de mayo de 2025 con los modelos Claude 4 y las integraciones para VS Code, JetBrains y GitHub Actions. El 9 de octubre de 2025 entran en beta pública los **plugins** con sus marketplaces, donde la comunidad publica skills, subagents e integraciones MCP. Las **skills**, instrucciones que se activan solas cuando hacen falta, se convierten en el mecanismo principal de extensión. La **Auto Memory** añade una memoria persistente que escribe el propio Claude, junto al `CLAUDE.md` que escribes tú.

En 2026 la ventana de contexto de 1 millón de tokens se convierte en la norma. Empieza con Opus 4.6 y Sonnet 4.6 y se extiende a toda la generación 5: en una base de código grande se nota mucho.

Detrás de esta historia hay una decisión clara: llevar el modelo **adonde está el código**, junto a `git`, `npm`, `pytest` y `docker`. No tienes que copiar el código en un chat. Te quedas en tu entorno, con las herramientas, los alias y los scripts que ya funcionan.

### 1.2 Claude Code frente a Lovable, Replit y otros entornos de IA

Muchos productos prometen escribir código con la IA, pero parten de ideas distintas. Antes de elegir uno, mira tres cosas: quién decide el stack, dónde se ejecuta la aplicación y si puedes partir de un repositorio que ya existe.

Las seis primeras herramientas de la tabla son *AI app builders*. Describes la aplicación, ves la vista previa en el navegador, la corriges a golpe de prompt y la publicas en su infraestructura. Van muy bien para prototipos, MVP y landing pages interactivas. Funcionan peor con código legacy, restricciones de stack y convenciones de equipo.

<!-- comprobado el 22 de diciembre de 2026 en la documentación oficial de Lovable, Bolt, v0, Base44, Emergent, Google AI Studio, Replit y Figma Make -->

| Herramienta | Stack | GitHub | Repositorio existente |
|-------------|------------------|----------------|----------------|
| **Lovable** | TanStack Start y PostgreSQL, sin elección | Sincronización en ambos sentidos | Solo desde un ZIP, y la app se reconstruye |
| **Bolt.new** (StackBlitz) | Frameworks JavaScript; nada de PHP o Python | Sincronización en ambos sentidos | Sí |
| **v0** (Vercel) | Next.js, React, Tailwind CSS | Ramas y pull requests | Sí |
| **Base44** (Wix) | React y Vite, con el backend de Base44 | Sincronización en ambos sentidos, de pago | No, hace falta el producto Base Code |
| **Emergent** | React o Next.js, FastAPI, MongoDB | Guardado manual, de pago | Sí, solo al crear el proyecto |
| **Google AI Studio** (Build) | React y Node.js, con Firebase | Sincronización en ambos sentidos | Sí |
| **Replit** | Libre: Python, Go, Rust, Vue y otros | Ramas y pull requests | Sí |
| **Claude Code** | El de tu proyecto | Tu Git | Sí, es el caso típico |

Fuera de la tabla está también **Figma Make**, que genera código React a partir de un prompt o de un diseño y lo [sincroniza con GitHub](https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub). Si le pides que cree el backend, la app y los datos se quedan en Figma y la conexión con GitHub todavía no está disponible. Como alternativa, puedes conectar un proyecto tuyo de Supabase.

Casi todos los app builders te dejan llevarte el código, pero comprueba qué se queda atrás. El código exportado de Base44, por ejemplo, sigue usando el [backend de Base44](https://docs.base44.com/documentation/building-your-app/developer-tools). El riesgo es real: Anything, la antigua Create.xyz, [cerró el editor](https://www.anything.com/docs/closure) el 11 de diciembre de 2026 y ha fijado el apagado del hosting para el 4 de enero de 2027.

**Replit** está a medio camino: es un entorno de desarrollo completo en el navegador, con un agente que modifica el código y lanza comandos. Acepta casi cualquier lenguaje y los repositorios existentes. Pero se ejecuta en su nube. No ve el Postgres instalado en tu portátil, ni tus alias ni tus scripts de build.

Otra familia es la de los **IDE con agente**: Copilot en VS Code, Antigravity de Google, Grok Build (antes Cursor) y Devin Desktop (antes Windsurf). Trabajan sobre tu código local como Claude Code, pero su centro es el editor, aunque algunos tienen también una versión de terminal. Claude Code acompaña al editor que ya usas.

**Claude Code** parte de *tu* entorno. Lee el código de verdad, aunque arrastre veinte años de capas superpuestas, ejecuta tus comandos y sigue las convenciones que escribes en `CLAUDE.md`. También puede crear una aplicación desde cero, pero el hosting y la base de datos los eliges tú. A cambio te pide algo de estudio al principio y que lo guíes con más atención que a un app builder.

Cómo elegir:

- Tienes que enseñar a un cliente un borrador interactivo antes de esta noche: un AI app builder.
- Quieres desarrollar en el navegador, sin configurar un entorno local: Replit.
- Quieres ver y retocar cada modificación dentro del editor: un IDE con agente.
- Tienes un repositorio serio, un equipo con sus convenciones y una pipeline que funciona: Claude Code.

También puedes combinarlos: un prototipo nacido en un app builder llega a GitHub y desde ahí continúa con Claude Code. Los demás agentes de terminal, como Codex y OpenCode, se comparan en el [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación).

### 1.3 Cuándo conviene usarlo

Cinco situaciones en las que Claude Code ahorra tiempo.

La primera es el **onboarding en un repositorio heredado**. Te llega el proyecto de un cliente que ha cambiado de proveedor, o un legacy interno sin documentación. Reconstruir a mano la arquitectura de quince mil archivos lleva días. Con Claude Code haces preguntas: una panorámica de las dependencias, los entry points principales, dónde vive la autenticación, cómo está estructurada la capa de datos. En una mañana tienes el mapa que tú solo habrías construido en una semana. Luego lo guardas en un `CLAUDE.md`, listo para la próxima sesión.

La segunda es la **refactorización guiada por los tests**. Tienes un módulo legacy que funciona pero da miedo tocar, con veinte años de parches y tests incompletos. Pides a Claude que lea el módulo y los tests, y que proponga los que faltan para los casos límite. Los apruebas o los corriges. Solo después pides el refactor. La suite se ejecuta en cada iteración y muestra enseguida qué se ha roto: los pasos siguen siendo pequeños y reversibles.

La tercera es el **bug difícil de reproducir**. Un test falla de vez en cuando en CI, y en local siempre sale en verde. Claude consulta los logs, aísla la llamada, formula hipótesis y las prueba una por una. Tú diriges la investigación. A menudo la causa aparece en veinte minutos, frente a las horas o los días de una búsqueda en solitario.

La cuarta son los **trabajos repetitivos que no merecen un script**: el boilerplate de un endpoint nuevo, una docena de archivos que migrar a un patrón nuevo, las cadenas que actualizar en varios idiomas. Por separado son poca cosa. Sumados cuestan horas cada semana.

La quinta es la **auditoría**. Claude lee la PR de un compañero y busca bugs, problemas de seguridad o violaciones de las convenciones. También puede revisar la compliance de un repo antes del lanzamiento, o una biblioteca de terceros que estás a punto de integrar. Aplica la checklist entera, siempre.

En otros casos **no tiene sentido**:

- la tarea se resuelve a mano en treinta segundos;
- el código es confidencial y la empresa no tiene una política sobre qué puede salir del perímetro;
- no quieres dedicar tiempo a escribir prompts claros y verificables.

La responsabilidad técnica sigue siendo tuya. Al agente le pasas la parte mecánica.

Hay además una ventaja que solo se ve al cabo de un tiempo. Las primeras sesiones parecen un experimento: un `CLAUDE.md` mínimo, algún que otro prompt. Al tercer o cuarto proyecto te das cuenta de que reutilizas los mismos patrones, las mismas convenciones, los mismos fragmentos de prompt. Es el momento de convertirlos en skills, slash commands y subagents. A partir de ahí cada proyecto nuevo arranca con un *kit* listo. Ya conoce tu stack, las reglas de revisión, el lenguaje de los commits y la checklist de seguridad. El primer proyecto te cuesta; desde el tercero empiezas a ganar.

### 1.4 La curva de aprendizaje

*¿Cómo de empinada es la curva, y cuánto cambiará mi forma de trabajar?* Menos de lo que temes, si hoy pides el código en el chat, lo pegas en el editor y lo adaptas al proyecto. Ya tienes medio camino hecho. Con Claude Code desaparece el copiar y pegar: el modelo escribe en tu repositorio, ante tus ojos, y lee el contexto real en lugar de tu descripción. Tú sigues pensando en el problema, dando instrucciones claras y evaluando el resultado.

El salto consiste en pasar de **hacer** el código a **dirigir y verificar** a quien lo hace. Lees lo que propone el agente, lo entiendes, lo aceptas o lo corriges. Pasas menos minutos tecleando lo que ya sabes. Pasas más decidiendo *qué* hacer, *cómo* probarlo y *qué* casos límite importan. Quien programa con cuidado se siente cómodo. Quien busca un atajo para no pensar se lleva una decepción.

Con esta guía te pones en marcha en una jornada de lectura activa y unas cuantas sesiones en un proyecto real. La primera semana irás algo más lento de lo habitual. Desde la segunda recuperas la inversión, y con un `CLAUDE.md` bien hecho y una skill personalizada la diferencia se nota sin necesidad de benchmarks.

### 1.5 La línea temporal de los modelos Claude

Claude Code es el programa, pero el trabajo lo hace el modelo que se ejecuta dentro. Saber cuál estás usando te sirve para tres cosas: elegir con `/model`, regular el esfuerzo con `/effort` (capítulo 4) y entender cuánto gastas.

En poco más de un año Anthropic ha publicado más de una docena de modelos. Las dos tablas parten de Opus 4.5 y llegan hasta el 22 de diciembre de 2026. Los precios y los valores por defecto cambian a menudo: antes de hacer cuentas, compruébalos en el sitio de Anthropic.

<!-- comprobado el 22 de diciembre de 2026 en la documentación de Anthropic (models overview, pricing, model-deprecations) y en el CHANGELOG de Claude Code -->

**De Opus 4.5 a Sonnet 5**

| Fecha | Modelo | $/MTok | En una frase |
|-----|------|---|-------|
| 24 nov. 2025 | Opus 4.5 | 5 / 25 | Opus a un tercio del precio, llega el effort |
| 5 feb. 2026 | Opus 4.6 | 5 / 25 | El primer Opus de 1M tokens |
| 17 feb. 2026 | Sonnet 4.6 | 3 / 15 | También Sonnet llega a 1M |
| 16 abr. 2026 | Opus 4.7 | 5 / 25 | Sigue las instrucciones al pie de la letra |
| 28 may. 2026 | Opus 4.8 | 5 / 25 | Ha aprendido a decir «no lo sé» |
| 9 jun. 2026 | Fable 5, Mythos 5 | 10 / 50 | La clase por encima de Opus |
| 30 jun. 2026 | Sonnet 5 | 2 / 10 | Mejor que Sonnet 4.6, y cuesta menos |

**Del verano de 2026 a hoy**

| Fecha | Modelo | $/MTok | En una frase |
|-----|------|---|-------|
| 24 jul. 2026 | Opus 5 | 5 / 25 | Cerca de Fable 5, a mitad de precio |
| 1 sept. 2026 | Fable 5.1, Mythos 5.1 | 10 / 50 | Releer la caché cuesta la cuarta parte |
| 22 sept. 2026 | Opus 5.5 | 4 / 20 | Baja el precio de Opus |
| 28 sept. 2026 | Sonnet 5.5 | 2 / 10 | Más rápido, con menos tokens |
| 7 oct. 2026 | Haiku 5.5 | 0,10 / 0,50 | El pequeño de 1M tokens |
| 9 nov. 2026 | Fable 5.2, Mythos 5.2 | 8 / 40 | Fable cuesta un 20% menos |
| 21 dic. 2026 | Opus 5.6 | 4 / 20 | El nuevo punto de partida |
| 21 dic. 2026 | Sonnet 5.6 | 2 / 10 | El nuevo Sonnet para ejecutar |

$/MTok indica los dólares por millón de tokens, de entrada y de salida. El precio de Haiku 5.5 vale hasta 100.000 tokens de prompt; después sube. Las fichas de cada modelo y la línea temporal están en el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos).

#### Los valores por defecto de hoy en Claude Code

Un alias es un nombre corto que apunta siempre al modelo más reciente de la familia. En la API de Anthropic la situación hoy es esta:

| Alias | Modelo | Effort por defecto |
|---|---|---|
| `opus` | Opus 5.6 | `medium` |
| `sonnet` | Sonnet 5.6 | `medium` |
| `haiku` | Haiku 5.5 | `medium` |
| `fable` | Fable 5.2 | `medium` |
| `opusplan` | Opus 5.6 en Plan Mode, Sonnet 5.6 en ejecución | `medium` |

Todos tienen la ventana de 1M tokens, sin el sufijo `[1m]`. El modelo por defecto de los planes Pro, Max, Ultra y Team es Opus 5.6. En el plan Enterprise sigue siendo Opus 5.5: Opus 5.6 y Sonnet 5.6 solo se pueden elegir después de que un administrador los haya habilitado. En Bedrock, Google Cloud y Microsoft Foundry los alias pueden apuntar a otros modelos: la lista está en la [configuración de los modelos](https://code.claude.com/docs/en/model-config).

<!-- comprobado el 22 de diciembre de 2026 en la página model-deprecations (tabla «Model status») -->

Dos modelos antiguos requieren atención si los has escrito en un script. Sonnet 4.5 se retiró el 30 de noviembre de 2026. Opus 4.5 se retirará el 22 de enero de 2027. Las fechas valen para la API de Anthropic y están en la página de [modelos obsoletos](https://platform.claude.com/docs/en/about-claude/model-deprecations).

#### Qué modelo elegir

Parte de **Opus 5.6** y cambia solo si tienes un motivo:

- **Sonnet 5.6** para ejecutar un plan ya escrito y para los subagents de dificultad media.
- **Haiku 5.5** para los trabajos repetitivos, donde importa el coste de cada llamada.
- **Fable 5.2** para los pocos trabajos en los que Opus se ha atascado.

Hasta el verano la escala era sencilla: cuanto más pagabas, más capaz era el modelo. Ahora ya no es tan lineal. En la tabla del anuncio, Opus 5.6 supera en casi todas las pruebas a Fable 5.2, que cuesta el doble, aunque la guía de Anthropic sigue indicando Fable como el más capaz. Sube un escalón solo cuando una prueba con tu código demuestre que hace falta.

La lista de precios también cuenta solo una parte del coste. Importan otras tres cosas:

- **El tokenizer.** Desde Opus 4.7 el mismo texto produce alrededor de un 30% más de tokens. Los precios de los modelos anteriores no se pueden comparar directamente.
- **La caché.** Releer el contexto ya enviado cuesta el 5% de la entrada en Opus 5.6 y Sonnet 5.6 y el 2,5% en Fable 5.2.
- **El effort.** Un nivel más alto produce más razonamiento, que se paga como salida.

La misma idea vuelve con `opusplan` ([sección 5.5](05-plan-mode.md#55-opusplan-el-modelo-adecuado-para-cada-cosa)) y con la elección del modelo para los subagents (capítulo 12).

### 1.6 Modelo y harness: qué convierte un modelo en un agente

Un modelo por sí solo no abre archivos, no lanza tests y no lee la salida de un compilador: recibe texto y produce texto. Lo que lo convierte en un agente es el software que lo rodea. Claude Code es esa capa: proporciona las herramientas y gestiona el contexto que ve el modelo. La documentación la llama **agentic harness** ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). La distinción sirve para todo el resto del libro. Los permisos, `CLAUDE.md`, las skills, MCP y los subagents actúan sobre el harness, no sobre el modelo.

#### El cerebro y el cuerpo

El **modelo** es el cerebro: lee el contexto, razona, decide el paso siguiente y la herramienta que va a usar. El harness es el cuerpo, con las manos y los utensilios. Construye el system prompt, describe las herramientas, ejecuta las llamadas y aplica los permisos. También decide qué entra en la ventana de contexto y qué sale de ella cuando se llena. Sin herramientas, Claude solo puede responder con texto.

Por eso **el mismo modelo puede dar resultados muy distintos en harness distintos**. Cambian las instrucciones de sistema, las herramientas y sus descripciones. Cambian también la compactación del contexto y el punto en que el agente se detiene a preguntar.

Anthropic dio una medida de ello en [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents). Claude Sonnet 3.5 alcanzó el estado del arte en SWE-bench Verified tras unos retoques precisos en las *descripciones* de las herramientas. El modelo era el mismo. Ya en 2024, en [Building effective agents](https://www.anthropic.com/research/building-effective-agents), la empresa aconsejaba cuidar la interfaz entre agente y máquina (la llamaba ACI) tanto como las interfaces para personas.

También Claude Code adapta el harness al modelo. Fíjate en las herramientas para la lista de tareas (`TaskCreate`, `TaskList` y similares). Están activas por defecto solo hasta Opus 4.7 y Sonnet 4.6 y en Haiku 4.5. Los modelos más recientes, explica la [tools reference](https://code.claude.com/docs/en/tools-reference), siguen el trabajo de varios pasos sin una checklist escrita, y esas definiciones ocupan contexto.

#### El ciclo agéntico

La documentación divide el ciclo en tres fases que se entrelazan: recoger el contexto, actuar, verificar los resultados. Visto desde fuera conviene descomponerlo un poco más:

1. **Objetivo**: describes qué quieres conseguir.
2. **Recogida del contexto**: el agente busca los archivos pertinentes, los lee, consulta `CLAUDE.md` y la salida de los comandos.
3. **Plan**: decide la secuencia de pasos. En Plan Mode el plan es explícito y lo apruebas tú ([capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)).
4. **Acción mediante herramientas**: modifica un archivo, lanza un comando, consulta un servicio.
5. **Observación**: lee la salida de los tests, el error del compilador, la respuesta de la API.
6. **Iteración**: corrige el rumbo y vuelve a empezar, hasta que la tarea está terminada o hace falta una decisión tuya.

El punto 5 distingue a un agente de un generador de código. En cada paso el agente debe recibir del entorno una respuesta real, que Anthropic llama *ground truth*. Así que el harness tiene que ejecutar los tests y la build y devolver el resultado al modelo. Tú sigues dentro del ciclo: interrumpes cuando quieras con `Esc`, o encolas una corrección mientras el agente trabaja.

Alrededor del ciclo, el harness gestiona tres cosas:

- **El contexto.** La ventana contiene la conversación, los archivos leídos, la salida de los comandos, `CLAUDE.md`, las memorias, las skills cargadas y las instrucciones de sistema. Cuando alcanza el umbral de compactación, Claude Code resume la conversación, y las instrucciones dadas al principio pueden perderse ([capítulo 8](08-contexto.md#8-gestión-del-contexto), en particular la [sección 8.5](08-contexto.md#85-compresión-compact-y-clear)).
- **Los permisos.** Qué acciones requieren confirmación lo establece el harness, con los modos de permiso y las reglas de `settings.json` ([capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles)).
- **Las instrucciones persistentes.** El system prompt lo define Anthropic, el `CLAUDE.md` lo escribes tú y el harness lo carga en cada sesión. Pon ahí las reglas duraderas, porque el historial se compacta.

#### Las herramientas fundamentales

Los harness de programación tienen más o menos las mismas herramientas de base. Las tablas recogen los nombres que usa Claude Code según la [tools reference](https://code.claude.com/docs/en/tools-reference). Son las cadenas que se escriben en las reglas de permiso, en las listas de herramientas de los subagents y en los matchers de los hooks.

**Trabajar con el código**

| Función | Herramienta en Claude Code | Por qué importa |
|----|-----|---------|
| Lectura de archivos | `Read` | Sin leer el código real el modelo trabaja de memoria e inventa |
| Escritura y modificación | `Write`, `Edit` | `Edit` sustituye un texto exacto y único: cambios precisos, verificables en un diff |
| Búsqueda en el código | `Glob`, `Grep` (véase más abajo) | Encontrar los archivos correctos antes de leerlos ahorra contexto |
| Shell | `Bash`, `PowerShell` | Tests, build, git: de aquí llega la verificación |
| Procesos largos | `Bash` en segundo plano, `Monitor` | Servidores de desarrollo y watch builds sin bloquear el ciclo |

**Organizar el trabajo y salir del proyecto**

| Función | Herramienta en Claude Code | Por qué importa |
|----|-----|---------|
| Planificación y tareas | `EnterPlanMode`, `ExitPlanMode`, `TaskCreate` y afines | Separan el pensar del hacer y llevan la cuenta de los pasos |
| Delegación | `Agent` | Un subagent trabaja en un contexto separado y devuelve un resumen |
| Preguntas al usuario | `AskUserQuestion` | Preguntas de opción múltiple para aclarar los requisitos antes de actuar |
| Web | `WebSearch`, `WebFetch` | Documentación actualizada más allá de la fecha de entrenamiento |
| Integraciones externas | herramientas de los servidores MCP, `ToolSearch` | Extienden el agente más allá del sistema de archivos; los esquemas se cargan bajo demanda |

La lista completa es más larga e incluye, por ejemplo, `LSP`, para el diagnóstico y la navegación del código. Dos detalles cambian de un entorno a otro:

- **Búsqueda.** En Windows `Glob` y `Grep` están activos por defecto. En macOS, Linux y WSL Claude Code busca con `find` y `grep` a través de `Bash`, en versiones integradas de `bfs` y `ugrep`.
- **Comandos en segundo plano.** En las sesiones desatendidas (Agent SDK, CI, nube) se detienen a los 30 minutos, ampliables hasta 2 horas. Con `claude -p "prompt"` el límite de partida es de 10 minutos. En las sesiones interactivas no hay límite. La lista se abre con `/tasks`.

#### Las partes de un harness

Cada parte del harness es una palanca distinta. Dos proyectos open source de 2026 las muestran bien.

**DeepSeek Harness** (`dsh`) es el harness de DeepSeek, en TypeScript y con licencia MIT. Su lema es *«everything is a plugin»*: cada parte es un módulo que sustituyes desde la configuración, incluido el ciclo agéntico. Sus paquetes son el inventario de un harness completo:

- la sesión y su persistencia, el system prompt y el contexto, la compactación;
- el adaptador hacia el modelo, las herramientas con sus descripciones, la shell y el sistema de archivos;
- los permisos y la sandbox;
- las skills, los subagents, el plan y los servidores MCP.

Con nombres casi idénticos, son las piezas de Claude Code que encontrarás en los próximos capítulos.

**Harness²** es un framework de investigación de Google Research (Apache 2.0, en Python), presentado en octubre de 2026 con un artículo científico. Identifica ocho componentes modificables: system prompt, guardarraíles, memoria, indicaciones sobre el uso de las herramientas, subagents, skills, scripts y plugins. Prueba modificaciones sobre la misma tarea y combina las que funcionan, **sin tocar los pesos del modelo**. En los benchmarks del proyecto basta una pasada para mejorar GLM-5 y Gemini 3.5 Flash respecto a su harness de partida. Usa OpenCode o Codex como ejecutores y, precisa el README, no es un producto oficial de Google.

En Claude Code el system prompt es de Anthropic, pero casi todas las demás partes las regulas tú. `CLAUDE.md` y las skills trabajan sobre el contexto, las reglas de permiso y la sandbox sobre los guardarraíles, los subagents sobre la delegación. Los hooks, los plugins y los mods cambian el comportamiento alrededor del ciclo. Si un agente se equivoca siempre de la misma manera, revisa estas partes antes de cambiar de modelo.

#### Un harness hecho en casa

El harness más pequeño posible se construye sobre la API. El mecanismo está en la documentación sobre [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview):

1. tu aplicación llama a la API con la conversación y la definición de las herramientas (nombre, descripción, esquema de los parámetros);
2. si el modelo quiere usar una herramienta, la respuesta termina con `stop_reason: "tool_use"` y contiene uno o más bloques `tool_use` con nombre y argumentos;
3. tu código ejecuta la operación;
4. una nueva llamada devuelve el resultado en un bloque `tool_result`;
5. se repite hasta que el modelo responde con el texto final.

Basta una veintena de líneas de código. Un producto tiene que hacer mucho más: decidir qué acciones permitir, aislar los comandos peligrosos, evitar que una salida gigantesca llene el contexto, guardar y retomar las sesiones. Para no reescribirlo todo está el [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), en Python y TypeScript. Tiene las mismas herramientas, el mismo ciclo y la misma gestión del contexto que Claude Code, con permisos, sesiones, hooks, subagents y MCP.

Cuánto camino hay entre las veinte líneas y un producto lo descubrí con **Hernesto** ([github.com/mavidasnc/hernesto](https://github.com/mavidasnc/hernesto)). Es un agente de terminal en Python, nacido como simple CLI para chatear con los modelos a través de OpenRouter. Paso a paso se ha convertido en un pequeño harness. Tiene un ciclo agéntico, las skills y un contexto construido a partir de archivos Markdown. Sus herramientas cubren archivos, shell, búsqueda y descarga de la web, correo IMAP, envío de emails, mensajes de Telegram y servidores MCP.

Cada herramienta de más ha exigido una regla de más:

- rutas confinadas en la carpeta de trabajo;
- confirmación para los comandos peligrosos, para enviar un email y para mover un mensaje a la papelera;
- un tope de gasto por sesión.

El README admite el punto débil: la herramienta `run_command` no tiene una sandbox de verdad. La confirmación protege de la distracción, no de un modelo que quisiera sortearla. Claude Code sí tiene sandbox, y quien la hace respetar es el sistema operativo. Pero tienes que activarla.

#### Qué hace bueno a un harness

Cuatro criterios para juzgar un harness, Claude Code incluido:

- **Permisos**: granulares por herramienta y por ruta, con modos distintos para contextos distintos. En Claude Code van del modo manual, que pide confirmación, al modo auto, en el que decide un classifier ([capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles), en particular la [sección 9.5](09-seguridad.md#95-modos-peligrosos)).
- **Sandboxing**: restricciones impuestas por el sistema operativo, que no dependen de la buena voluntad del modelo. La [sandbox de Bash](https://code.claude.com/docs/en/sandboxing) usa Seatbelt en macOS y bubblewrap en Linux y WSL2, y en Windows nativo no está soportada. Está desactivada hasta que la activas con `/sandbox`. Limita los daños de un error, pero Anthropic advierte que no es una frontera de seguridad: contra un ataque hace falta un contenedor o una máquina virtual ([sección 9.8](09-seguridad.md#98-sandbox-y-managed-settings)).
- **Gestión del contexto**: compactación automática, skills y esquemas MCP cargados bajo demanda, subagents con una ventana propia ([capítulo 8](08-contexto.md#8-gestión-del-contexto)).
- **Extensibilidad**: conocimiento, herramientas y automatizaciones que se añaden sin tocar el producto. En Claude Code pasa por skills, MCP ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)), subagents ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)), hooks, plugins y mods. Los mods cambian la interfaz y el comportamiento desde dentro, desde la v2.1.287 ([sección 14.8](14-plugins.md#148-mods-plugins-que-cambian-claude-code-desde-dentro)). El mapa completo está en la [sección 14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa).

También los app builders y los IDE con agente de la [sección 1.2](#12-claude-code-frente-a-lovable-replit-y-otros-entornos-de-ia) son harness. Cambian dónde se ejecuta el código, qué herramientas se exponen y cuánto control te queda a ti. La comparación entre Claude Code y los demás harness de programación, con el mismo esquema para cada uno, está en el [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación).

### 1.7 Del prompt engineering al graph engineering

En pocos años han pasado bastantes etiquetas que terminan en «engineering»: prompt, context, harness, loop y, por último, graph. En parte son modas, nacidas en un blog o en un post. Pero por debajo se ha movido de verdad el punto en el que el desarrollador pone su trabajo.

Léelas como **capas que se suman**, no como fases que se sustituyen. El prompt sigue dentro del contexto, el contexto dentro del harness, el harness bajo el loop. Cada capa hereda los defectos de la que tiene debajo. La tabla indica cuándo se afianzó cada término: la práctica a menudo es anterior.

| Fase | Periodo | Pregunta | Qué cambia |
|-----|----|--------|--------|
| Prompt engineering | 2020-2022 | ¿Cómo formulo la petición? | La salida depende de la formulación |
| Context engineering | junio de 2025 | ¿Qué debe ver el modelo? | Se cuida toda la ventana, en cada turno |
| Harness engineering | febrero de 2026 | ¿En qué entorno trabaja el agente? | Herramientas, permisos, verificaciones, correcciones permanentes |
| Loop engineering | junio de 2026 | ¿Quién escribe el siguiente prompt? | El humano sale del ciclo turno a turno |
| Graph engineering | julio de 2026 | ¿Quién controla a quién entre agentes y loops? | Del ciclo único a la red de ciclos |

#### Prompt engineering

Es la capa más antigua: formular la petición de modo que el modelo produzca lo que hace falta. El término se difunde en 2020 con GPT-3, cuando se descubre que unos pocos ejemplos bien elegidos en el prompt bastan para que ejecute tareas nuevas. Antes había que entrenar el modelo. Se hace popular con ChatGPT, a finales de 2022. La paternidad está en disputa y aquí no la atribuyo. En Claude Code cada sesión sigue partiendo de un prompt, que sin embargo produce una acción y no solo una respuesta. De ello se ocupa el [capítulo 6](06-prompt-engineering.md#6-prompt-engineering-escribir-prompts-eficaces).

#### Context engineering

En junio de 2025 Tobi Lütke, CEO de Shopify, [escribe en X](https://x.com/tobi/status/1935533422589399127) que prefiere «context engineering» a «prompt engineering». Según él, describe mejor la habilidad central: proporcionar todo el contexto que hace resoluble la tarea. El 25 de junio Andrej Karpathy [se suma](https://x.com/karpathy/status/1937902205765607626), y habla del arte de llenar la ventana con la información adecuada para el paso siguiente.

El 29 de septiembre de 2025 Anthropic formaliza el concepto en [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). Son las estrategias para mantener el conjunto óptimo de tokens durante la inferencia. Ya no se cuida un solo mensaje. Se cuida toda la ventana, en cada turno: system prompt, herramientas, archivos leídos, historial, memoria. En el libro hablan de ello la [sección 6.4.4](06-prompt-engineering.md#644-context-engineering-elegir-qué-entra-en-la-ventana), el [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory) sobre `CLAUDE.md` y Auto Memory y el [capítulo 8](08-contexto.md#8-gestión-del-contexto) sobre la gestión del contexto.

#### Harness engineering

El 5 de febrero de 2026 Mitchell Hashimoto describe en [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) la regla que llama *engineering the harness*. Cada vez que el agente se equivoca, inviertes el tiempo necesario para que no vuelva a cometer nunca ese error. Le das instrucciones persistentes y herramientas para verificarse por sí solo. Ese mismo mes OpenAI publica un informe titulado precisamente [«Harness engineering»](https://openai.com/index/harness-engineering/), firmado por Ryan Lopopolo, y el término se consolida.

La pregunta pasa a ser en qué entorno trabaja el modelo: qué herramientas tiene, qué permisos, qué verificaciones lo corrigen. Es el harness de la [sección 1.6](#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente). Lo volverás a encontrar en los permisos (capítulo 9), en los hooks (capítulo 13) y en la comparación del [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación).

#### Loop engineering

A principios de junio de 2026 Boris Cherny, responsable de Claude Code en Anthropic, cuenta en una entrevista que ya no escribe prompts a Claude. Escribe loops que se ejecutan por su cuenta. El 7 de junio Addy Osmani da nombre a la práctica en el artículo [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) y la sitúa «un piso por encima del harness». Advierte también que un loop sin vigilancia se equivoca sin vigilancia.

El desarrollador ya no dialoga turno a turno. Diseña el sistema que genera el siguiente prompt y su disparador, es decir, un horario o un evento del repositorio. Sobre todo, fija una condición de parada que una máquina pueda verificar. En Claude Code usas `/loop` y `/schedule` (capítulo 4) y los [workflows dinámicos](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos) de la sección 15.11. La condición de finalización la fija `/goal` ([sección 15.12](15-workflows-avanzados.md#1512-dar-un-objetivo-verificable-goal)).

#### Graph engineering

Es el término más joven y el más frágil. Lo amplifica Peter Steinberger con [un post en X](https://x.com/steipete/status/2078277297791189132) del 18 de julio de 2026. Pregunta si todavía se habla de loops o si ya se ha pasado a los grafos. No lo acuñó él: hay usos aislados que se remontan a 2024. Cuatro días después LangChain [reivindica](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) que lo practica desde hace tres años y lo define, con cierta ironía, como el último producto de la fábrica de contenidos de X.

Hoy circulan al menos tres significados:

- un grafo de workflow que impone recorridos predeterminados a uno o más agentes, al estilo de LangGraph;
- una red de agentes y de loops que se controlan mutuamente;
- un uso de los knowledge graphs para construir el contexto, que en realidad pertenece al context engineering.

En este libro vale el segundo. El loop individual se convierte en un ladrillo, y tú decides qué agentes existen, quién verifica a quién y en qué punto firma un ser humano. Las herramientas son los subagents y los Agent Teams del [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado) y, a mayor escala, los workflows dinámicos de la sección 15.11.

#### Los contrapuntos

Otras tres etiquetas no forman parte de la secuencia. El **vibe coding**, bautizado por Karpathy en febrero de 2025, es un estilo: aceptas el código generado sin leerlo. Es cómodo para un prototipo y peligroso en cualquier otro sitio. El **agentic engineering**, propuesto por el propio Karpathy a principios de febrero de 2026, es el nombre general para el trabajo de quien orquesta agentes y los supervisa. Comprende harness, loop y graph. El **spec-driven development**, impulsado entre otros por el Spec Kit de GitHub en septiembre de 2025, hace de la especificación la fuente de verdad. Es pariente cercano del Plan Mode ([capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)).

#### La lección operativa

Los nombres más recientes quizá no sobrevivan al año. La dirección permanece: te alejas de la respuesta individual y trabajas sobre el sistema que produce las respuestas. Pero ninguna capa vuelve inútil a la anterior. Un loop construido sobre un contexto confuso repite la confusión en cada vuelta. Una red de agentes sin verificaciones fiables multiplica los errores.

Por eso el libro avanza desde abajo: primero el prompt y el contexto, luego permisos, hooks y extensiones, por último subagents, workflows y objetivos verificables. Sube de capa solo cuando la de debajo aguante.

---

> ← [Introducción](00-introduccion.md) | [Índice](README.md) | [2. Instalación y configuración](02-instalacion.md) →
