# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) | [Índice](README.md) | [8. Gestión del contexto](08-contexto.md) →

---

## 7. Memoria persistente: CLAUDE.md y Auto Memory

Claude Code tiene **dos mecanismos de memoria persistente** que conviven y se complementan: `CLAUDE.md` (contrato estático escrito por ti) y Auto Memory (aprendizajes dinámicos escritos por el modelo). Entender cómo funcionan juntos es lo que separa un uso ocasional de la CLI de un uso profesional.

La primera parte de este capítulo (7.1-7.6) cubre `CLAUDE.md`: qué es, cómo se genera, qué contiene, ejemplos de proyecto, jerarquía en monorepos con imports y reglas modulares, buenas prácticas nacidas en la comunidad. La segunda (7.7-7.13) cubre Auto Memory: el sistema introducido en la v2.1.32 (con el nombre auto-memory y el comando `/memory` desde la v2.1.59) en el que Claude anota de forma autónoma lo que aprende de tus correcciones y lo vuelve a aplicar en las sesiones siguientes.

El archivo `CLAUDE.md` en la raíz del proyecto es el **contrato** entre tú y Claude. Se lee automáticamente en cada sesión y proporciona el contexto persistente que, de otro modo, tendrías que repetir cada vez. Es también el **destino natural de los prompts que funcionan y se repiten**: cuando te das cuenta de que escribes la misma instrucción en muchas sesiones distintas, su sitio está aquí (ver [capítulo 6](06-prompt-engineering.md#6-prompt-engineering-escribir-prompts-eficaces) sobre prompt engineering, en particular el principio de «promoción» del prompt).

Si el repositorio ya está configurado para otros agentes de programación con un archivo `AGENTS.md`, desde la v2.1.277 Claude Code lo lee como instrucciones de proyecto, pero por defecto solo cuando en el directorio de trabajo y en los superiores no encuentra ningún `CLAUDE.md`, `.claude/CLAUDE.md` o `CLAUDE.local.md`. El comportamiento se cambia desde `/config`, en la opción **Project instructions**, por ejemplo para que lea ambos archivos; la comparación entre las convenciones de los distintos harness está en el [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación).

### 7.1 Generar CLAUDE.md con /init

En un proyecto nuevo en el que `CLAUDE.md` todavía no existe, la forma más rápida de empezar es el comando `/init`. Si lo lanzas desde la raíz del proyecto, Claude analiza el codebase (estructura de carpetas, `package.json`/`composer.json`/`requirements.txt`, archivos de configuración, README, tests si los hay) y genera un borrador de `CLAUDE.md` con el stack detectado, los comandos principales y las convenciones deducidas.

```bash
# Desde la raíz del proyecto
claude
> /init
```

La salida es un **buen punto de partida**, no un archivo definitivo. Hay que releerla siempre y enriquecerla a mano por dos razones:

- Claude puede inferir mal las convenciones cuando el código existente no es uniforme (p. ej. la mitad del proyecto en camelCase, la otra mitad en snake_case)
- las **reglas tribales** que no están escritas en el código, como «aquí no se usa jQuery», «cada endpoint debe tener un esquema Zod» o «los tests tocan la base de datos real, nunca mocks», Claude no puede inventárselas: tienes que añadirlas tú.

Considera `/init` un scaffolding: te ahorra 20 minutos de escritura inicial, luego te toca a ti.

Si ya existe un `CLAUDE.md`, `/init` no lo sobrescribe, sino que propone mejoras. Si configuras la variable de entorno `CLAUDE_CODE_NEW_INIT=1`, el comando se convierte en un recorrido interactivo en varias fases: pregunta qué elementos preparar (archivo `CLAUDE.md`, skills y hooks), explora el codebase con un subagent, completa lo que falta con preguntas de detalle y presenta una propuesta para revisar antes de escribir ningún archivo. `/init` lee también las instrucciones de otras herramientas, como las reglas de Cursor (`.cursor/rules/` o `.cursorrules`) y de Copilot (`.github/copilot-instructions.md`), y con la variable configurada también `AGENTS.md` y las reglas de Devin, Windsurf y Cline. Para una migración más amplia existe `/import`, que añade al final del `CLAUDE.md` correspondiente una copia única de los archivos de instrucciones como `AGENTS.md` y trae consigo servidores MCP, comandos, subagents y skills.

### 7.2 Qué poner en CLAUDE.md

Una buena estructura incluye:

1. **Descripción del proyecto**: qué es, a quién sirve
2. **Stack tecnológico**: lenguajes, frameworks, versiones
3. **Convenciones de código**: naming, patrones, estilo de los comentarios
4. **Comandos principales**: build, test, lint, deploy
5. **Arquitectura de alto nivel**: carpetas clave, flujo de datos
6. **Qué NO hacer**: antipatrones, reglas inquebrantables

La documentación oficial sugiere también un criterio para decidir *cuándo* añadir algo: Claude comete el mismo error por segunda vez, una code review detecta algo que debería haber sabido, te sorprendes repitiendo en el chat la corrección ya dada en la sesión anterior, o un compañero nuevo necesitaría el mismo contexto para ser productivo. Otras recomendaciones, verificadas a 1 de octubre de 2026:

- **Longitud**: el objetivo es quedarse por debajo de las 200 líneas por archivo, porque los archivos más largos consumen más contexto y reducen la adherencia a las instrucciones. Los procedimientos de varios pasos van en una skill; las reglas que valen para una sola parte del codebase, en una regla con `paths:` (ver [sección 7.5](#75-claudemd-jerárquicos)).
- **Comentarios HTML**: los comentarios a nivel de bloque (`<!-- notas para los mantenedores -->`) se eliminan antes de que el contenido entre en el contexto, así que sirven para dejar notas a los seres humanos sin consumir tokens; los que están dentro de los bloques de código permanecen.
- **Revisión periódica**: desde la v2.1.283 `/doctor prompt-audit` analiza `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, reglas, skills, subagents y output styles en busca de instrucciones escritas para modelos anteriores, referencias a archivos o comandos inexistentes y contradicciones, y propone cambios que aplica solo si se lo pides.
- **Compactación**: una sección `# Compact instructions` en el `CLAUDE.md` de la raíz del proyecto indica qué conservar cuando la conversación se resume con `/compact` (ver [capítulo 8](08-contexto.md#8-gestión-del-contexto)).

### 7.3 Ejemplo 1: plugin de WordPress

```markdown
# WP Access Control Block

## Descripción
Plugin de WordPress que añade un bloque Gutenberg para controlar
la visibilidad de los contenidos según el estado de login del usuario.

## Stack
- PHP 8.1+
- WordPress 6.0+
- JavaScript con @wordpress/scripts (JSX)
- SCSS con metodología BEM

## Convenciones
- Comentarios en el código: **italiano**
- README y documentación de usuario: **inglés**
- Naming PHP: PSR-12, namespace `Mavida\WPAccessControl\`
- Naming JS: camelCase, componentes React en PascalCase
- CSS: BEM estricto (`.block__element--modifier`)

## Comandos
- Build: `npm run build`
- Dev watch: `npm run start`
- Lint PHP: `composer lint`
- Lint JS: `npm run lint:js`
- Tests PHP: `composer test`

## Estructura
- `src/` — fuentes JS/SCSS (JSX, SCSS)
- `build/` — salida compilada (no tocar a mano)
- `includes/` — lógica PHP del lado del servidor
- `block.json` — manifest del bloque

## Reglas inquebrantables
- NO usar jQuery en los componentes nuevos
- NO hacer commit de archivos en `build/`
- Cada hook PHP debe tener verificación de nonce
- Los render callbacks del lado del servidor deben estar **escapados** con las funciones de WP
```

### 7.4 Ejemplo 2: proyecto Node/TypeScript genérico

```markdown
# API Analytics Service

## Descripción
Microservicio REST para recoger y agregar eventos de analytics.

## Stack
- Node.js 22 LTS
- TypeScript 5.4 (strict mode)
- Fastify 4
- PostgreSQL 16 + Prisma ORM
- Vitest para los tests

## Convenciones
- Todos los tipos exportados deben estar en `src/types/`
- Esquemas Zod para validar la entrada (nunca fiarse del cliente)
- Comentarios JSDoc en todas las funciones públicas
- Nada de `any`, usa `unknown` y narrow

## Comandos
- Dev: `pnpm dev`
- Build: `pnpm build`
- Test: `pnpm test`
- Test coverage: `pnpm test:coverage`
- Migraciones DB: `pnpm prisma migrate dev`

## Arquitectura
- `src/routes/` — endpoints HTTP
- `src/services/` — lógica de negocio
- `src/repositories/` — acceso a datos
- `src/schemas/` — validación Zod

## Reglas inquebrantables
- NO importar directamente el cliente Prisma en `routes/` — pasar por `repositories/`
- Cada endpoint debe tener un esquema Zod para body/params/query
- Tests obligatorios para cada service nuevo
```

### 7.5 CLAUDE.md jerárquicos

Claude Code no lee un solo `CLAUDE.md`: lee **más de uno**, en orden, de lo general a lo particular. Los archivos encontrados se **concatenan** en el contexto y no se sobrescriben entre sí: los más específicos llegan después, así que Claude los lee en último lugar, pero ante instrucciones contradictorias la documentación avisa de que puede elegir una de forma arbitraria, y por eso conviene mantenerlos coherentes. La jerarquía completa, en orden de carga, es:

1. archivo de **managed policy**: `/Library/Application Support/ClaudeCode/CLAUDE.md` en macOS, `/etc/claude-code/CLAUDE.md` en Linux y WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` en Windows; lo distribuye el departamento de IT de la empresa, vale para todos los usuarios de la máquina y no se puede excluir
2. `~/.claude/CLAUDE.md`: **reglas globales del usuario**
3. `<monorepo-root>/CLAUDE.md`: **reglas del monorepo**
4. `<project>/CLAUDE.md` o `<project>/.claude/CLAUDE.md`: **reglas del proyecto concreto**, compartidas con el equipo a través de git
5. `<project>/CLAUDE.local.md`: **preferencias personales sobre el proyecto** (ver sección 7.13)

En la práctica, al arrancar, Claude Code carga los `CLAUDE.md` y los `CLAUDE.local.md` del directorio de trabajo y de todos los superiores, ordenados desde la raíz del sistema de archivos hacia abajo; en cada directorio `CLAUDE.local.md` se añade después de `CLAUDE.md`. Los archivos que están en los **subdirectorios** del directorio de trabajo, en cambio, no entran al arrancar: se cargan **bajo demanda**, cuando Claude lee un archivo de ese subdirectorio. Para comprobar qué se ha cargado de verdad basta con `/context`, en el apartado **Memory files**.

#### Reglas globales del usuario (`~/.claude/CLAUDE.md`)

Es tu archivo personal, válido en **todos los proyectos** que abres desde esta máquina. Lo encuentras en:

- **Linux/macOS**: `~/.claude/CLAUDE.md`
- **Windows**: `C:\Users\<tu-usuario>\.claude\CLAUDE.md`

Ahí metes tus **preferencias transversales**: idioma de los comentarios, estilo de las respuestas, herramientas que usas siempre, cosas que no hay que hacer nunca, sea cual sea el proyecto. Es el sitio adecuado para «yo escribo los comentarios en italiano» o «no me propongas nunca soluciones con jQuery si existe una alternativa vanilla».

#### Qué es un monorepo

Un **monorepo** es un único repositorio Git que contiene **varios proyectos relacionados** en lugar de uno por proyecto. Es muy común en el desarrollo moderno: una empresa que mantiene juntos varios plugins de WordPress, o un equipo que guarda en el mismo repo una API, un frontend y una biblioteca compartida.

Una estructura típica:

```
my-monorepo/
├── CLAUDE.md                    ← reglas comunes a todos los subproyectos
├── plugins/
│   ├── access-control/
│   │   └── CLAUDE.md            ← reglas específicas de este plugin
│   └── analytics/
│       └── CLAUDE.md            ← reglas específicas de este plugin
└── shared/
    └── utils/
```

El `CLAUDE.md` a nivel de monorepo recoge lo que es **común**: convenciones de naming, stack base, comandos de build orquestados. Los `CLAUDE.md` de los proyectos individuales cubren las **particularidades**: reglas que valen solo para ese subproyecto.

#### Diferencias respecto al proyecto único

Cuando trabajas en un proyecto aislado (no en un monorepo), la jerarquía se reduce a dos niveles, reglas de usuario más reglas de proyecto, y el `CLAUDE.md` del proyecto contiene todo lo que en un monorepo estaría repartido en dos archivos. No hay nada de malo en ello: la jerarquía existe para evitar duplicación, no para ser obligatoria.

#### Ejemplo práctico de tres niveles

Supongamos que desarrollas plugins de WordPress y guardas tu trabajo en un monorepo.

**`~/.claude/CLAUDE.md`**, con las preferencias personales válidas en todas partes:

```markdown
# Preferencias personales

- Comentarios en el código: italiano
- Respuestas: concisas, ve directo al grano, sin preámbulos
- Cuando propongas código PHP, sigue siempre PSR-12
- No propongas soluciones con jQuery si existe una alternativa en vanilla JS
- Antes de cambios estructurales grandes, pide confirmación
```

**`<monorepo-root>/CLAUDE.md`**, con las reglas comunes a todos los plugins del monorepo:

```markdown
# Monorepo de plugins WordPress

## Stack común
- PHP 8.1+, WordPress 6.4+
- Build con @wordpress/scripts (npm)
- Tests con PHPUnit + WP Test Suite

## Convenciones comunes
- Namespace raíz: `MyCompany\`
- Todos los plugins llevan el prefijo `mc-` (p. ej. `mc-access-control`)
- Los archivos de traducción viven en `<plugin>/languages/`

## Comandos orquestados
- Build de todos los plugins: `npm run build:all`
- Test de todos los plugins: `composer test:all`

## Reglas inquebrantables
- Cada hook debe verificar nonce y capability
- Ninguna salida sin escapar: usar `esc_html`, `esc_attr`, `wp_kses_post`
```

**`<monorepo-root>/plugins/access-control/CLAUDE.md`**, con las reglas válidas solo para este plugin:

```markdown
# Plugin: Access Control

## Descripción
Bloque Gutenberg para controlar la visibilidad de los contenidos
según el estado de login del usuario.

## Particularidades
- Block name: `mycompany/access-control`
- Render del lado del servidor vía `render_callback` (sin JS en el frontend)
- Las reglas de visibilidad están en `includes/Visibility/Rules.php`

## Qué NO tocar
- No modificar `block.json` sin regenerar el asset manifest
- Los filtros `mc_access_control_can_view` son API pública: nada de breaking changes
```

Cuando abres Claude Code dentro de `plugins/access-control/`, ve los tres niveles combinados: tus preferencias + convenciones del monorepo + particularidades del plugin. Tú escribes cada regla **una sola vez, en el nivel adecuado**, y la reutilizas automáticamente allí donde tenga sentido.

#### Excluir archivos concretos con `claudeMdExcludes`

En un monorepo muy grande puede ocurrir que los `CLAUDE.md` de otros equipos, presentes en los directorios superiores, contengan instrucciones irrelevantes para tu trabajo. El ajuste `claudeMdExcludes` permite saltárselos indicando rutas o patrones glob, que se comparan con la ruta absoluta de los archivos; conviene ponerlo en `.claude/settings.local.json`, para que la exclusión quede local a tu máquina:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

La clave se puede configurar en cualquier nivel (usuario, proyecto, local o managed policy) y los arrays de los distintos niveles se suman. El único archivo que no se puede excluir es el `CLAUDE.md` de managed policy.

#### Importar archivos con la sintaxis `@path`

Un `CLAUDE.md` puede incluir otros archivos con la sintaxis `@ruta/del/archivo`: los archivos importados se expanden y se cargan en el contexto al arrancar, junto con el `CLAUDE.md` que los referencia. Las reglas, verificadas en la documentación a 1 de octubre de 2026, son estas:

- se admiten rutas relativas y absolutas, y las relativas se resuelven respecto al **archivo que contiene el import**, no al directorio de trabajo;
- un archivo importado puede importar otros, hasta una profundidad máxima de **cuatro saltos**;
- una ruta con espacios requiere una barra invertida antes de cada espacio (`@Design\ Docs/api.md`), mientras que una ruta entre comillas no se importa en absoluto;
- los imports dentro de code spans y bloques de código se ignoran, así que para citar una ruta sin importarla basta encerrarla entre backticks;
- un import en un archivo de proyecto que apunta **fuera del directorio de trabajo**, por ejemplo a la home, se considera externo: la primera vez Claude Code muestra una ventana de aprobación con la lista de archivos y, si rechazas, los imports quedan desactivados sin que la petición vuelva a aparecer. La protección existe porque en un proyecto compartido los archivos pueden llegar con commits de otras personas; los imports en los archivos de usuario, como `~/.claude/CLAUDE.md` y `~/.claude/rules/`, se cargan en cambio sin confirmación.

```markdown
Visión general del proyecto en @README.md, comandos npm en @package.json.

# Instrucciones adicionales
- Flujo git: @docs/git-instructions.md
```

Una advertencia importante: los imports **organizan** un archivo largo pero **no reducen su coste en contexto**, porque los archivos importados también se cargan al arrancar. Si el objetivo es ahorrar tokens, la herramienta adecuada son las reglas con `paths:` descritas más abajo. Un uso típico de los imports es compartir las instrucciones con otros harness: un `CLAUDE.md` que contiene `@AGENTS.md`, seguido solo de las instrucciones específicas para Claude, permite mantener un único archivo común a todas las herramientas (ver [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación)).

#### Reglas modulares: `.claude/rules/` y `~/.claude/rules/`

En los proyectos más grandes las instrucciones se pueden dividir en varios archivos Markdown dentro de `.claude/rules/`, un tema por archivo (`testing.md`, `api-design.md`); la carpeta se explora de forma recursiva, así que se puede organizar en subcarpetas como `frontend/` o `backend/`. Una regla sin frontmatter se carga al arrancar con la misma prioridad que `.claude/CLAUDE.md`. Con el campo `paths:` en el frontmatter YAML, en cambio, la regla se vuelve **condicional**: entra en el contexto solo cuando Claude lee un archivo que coincide con uno de los patrones glob indicados.

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# Reglas para las API

- Cada endpoint valida la entrada
- Usa el formato estándar de las respuestas de error
```

`paths` es el único campo del frontmatter que Claude Code lee de una regla (los demás se ignoran sin errores), acepta una lista YAML o una cadena separada por comas y admite las llaves para indicar varias extensiones en un solo patrón (`src/**/*.{ts,tsx}`). Es la herramienta más eficaz para mantener ligero el `CLAUDE.md` principal, porque las instrucciones que afectan a una sola parte del codebase no pesan en las sesiones que no la tocan.

Las reglas personales válidas en todos los proyectos de la máquina van en `~/.claude/rules/`. Claude Code las carga antes que las de proyecto, que por tanto aparecen más adelante en el contexto, pero ninguno de los dos conjuntos prevalece sobre el otro: si una regla de usuario y una de proyecto se contradicen, Claude puede seguir una u otra. La carpeta de proyecto admite también enlaces simbólicos, útiles para compartir un conjunto de reglas entre varios repositorios; un enlace que apunta fuera del directorio de trabajo, sin embargo, se trata como un import externo y las reglas enlazadas se cargan solo tras la aprobación de los imports externos del proyecto, por lo que la vía más sencilla para las reglas personales sigue siendo `~/.claude/rules/`.

### 7.6 La lección de Karpathy y las cuatro reglas de Forrest Chang

El 26 de enero de 2026 Andrej Karpathy, cofundador de OpenAI y exdirector de IA de Tesla, publicó en X [un hilo](https://x.com/karpathy/status/2015883857489522876) destinado a convertirse en uno de los textos más citados del año en la comunidad de las herramientas agénticas. Contaba que había pasado, en pocas semanas, de un flujo de trabajo compuesto en un 80% por escritura manual y en un 20% por agentes a uno exactamente invertido, y definía el cambio como *"easily the biggest change to my basic coding workflow in 2 decades of programming"*. El valor del hilo, sin embargo, no está en el entusiasmo, que a Karpathy le sobra desde hace años, sino en la lucidez del diagnóstico: los errores de los modelos ya no son errores de sintaxis, sino *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*, errores conceptuales sutiles del tipo que cometería un desarrollador junior con prisas.

#### El diagnóstico: tres defectos recurrentes

El diagnóstico identifica tres defectos recurrentes que cualquiera que haya usado Claude Code durante más de una semana reconocerá al instante. El primero es el de las **suposiciones silenciosas**: los modelos deciden algo por ti y siguen adelante sin verificarlo (*"they make wrong assumptions on your behalf and just run along with them without checking"*), no gestionan su propia confusión, no piden aclaraciones y no sacan a la luz las incoherencias que encuentran. El segundo es el **over-engineering crónico**: complican código y API, inflan las abstracciones y no limpian el código muerto que ellos mismos han generado. El tercero es la tendencia a **modificar o eliminar código y comentarios «que no les gustan»** como efecto colateral de una intervención pedida en otro sitio. El consejo operativo más citado del hilo, que da la vuelta a la manera habitual de escribir prompts, es una sola frase: *"Don't tell it what to do, give it success criteria and watch it go"*, es decir, no le digas qué hacer, dale criterios de éxito verificables y déjalo iterar hasta que los cumpla.

#### El archivo de Forrest Chang y las cuatro reglas

Al día siguiente, el 27 de enero de 2026, el desarrollador conocido en GitHub como **Forrest Chang** (nombre real Jiayuan Zhang, fundador de la startup Multica) convirtió aquel diagnóstico en terapia: un único archivo `CLAUDE.md` de 65 líneas, sin una sola línea de código ejecutable, publicado en el repositorio [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). El archivo codifica las observaciones de Karpathy en cuatro reglas de comportamiento que Claude Code lee al inicio de cada sesión, y se ha convertido en uno de los repositorios de crecimiento más rápido de la historia de GitHub: unas 5.800 estrellas el primer día y unas 227.000 a finales de octubre de 2026, nueve meses después de su publicación. Una aclaración obligada, ya que media internet lo llama «el CLAUDE.md de Karpathy»: Karpathy identificó los problemas, pero el archivo lo escribió Chang, y Karpathy nunca lo ha avalado públicamente.

Las cuatro reglas, con las fórmulas originales del archivo:

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*): declarar las hipótesis de forma explícita, presentar las interpretaciones alternativas en lugar de elegir una en silencio, pararse y preguntar cuando algo no está claro.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*): el mínimo código que resuelve el problema, ninguna funcionalidad no pedida, ninguna abstracción para código usado una sola vez; si doscientas líneas podían ser cincuenta, se reescriben.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*): tocar solo lo necesario, nada de refactorizaciones de paso, eliminar los imports y las funciones que las propias modificaciones han dejado huérfanos pero no el código muerto preexistente.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*): transformar las peticiones vagas en objetivos verificables, de modo que «añade la validación» se convierte en «escribe los tests para las entradas no válidas, luego haz que pasen».

Si hablo de él en este capítulo es porque el archivo de Chang es el ejemplo más logrado de `CLAUDE.md` entendido como **documento de restricciones** en lugar de como descripción del proyecto: no le explica nada al modelo, interrumpe sus comportamientos por defecto antes de que causen daños. Su fuerza está en la brevedad, porque 65 líneas caben en cualquier ventana de contexto a un coste insignificante, mientras que la acumulación indiscriminada de reglas produce la dilución de la que hablo en el [capítulo 8](08-contexto.md#8-gestión-del-contexto). La manera correcta de usarlo no es instalarlo y olvidarse, sino tratarlo como un esqueleto que adaptar a las convenciones del propio proyecto, junto a las secciones descriptivas vistas en 7.2 y no en su lugar: las cuatro reglas gobiernan el *cómo* trabaja el agente, mientras que stack, comandos y arquitectura siguen siendo información que solo tú puedes proporcionar.

#### Dos notas de método

Dos notas de método, en el espíritu anti-hype de esta guía. La primera: en torno al archivo circulan cifras virales sin metodología ni fuente primaria, como la supuesta reducción de los «errores del 40% al 3%»; también aquí vale la regla aplicada a Caveman en la sección 10.3.5, es decir, que los benchmarks sin método se dejan donde están, porque el valor documentado del archivo está en su difusión y en la calidad de la síntesis, no en porcentajes milagrosos. La segunda: un `CLAUDE.md`, por bien escrito que esté, atenúa tendencias que nacen del entrenamiento del modelo pero no las elimina; las cuatro reglas reducen la frecuencia de los comportamientos no deseados, no anulan la necesidad de releer lo que el agente produce.

Hay, por último, un hilo que une esta historia con una intuición más antigua del propio Karpathy. Ya en [marzo de 2025](https://x.com/karpathy/status/1899876370492383450) observaba que casi toda la documentación técnica sigue escrita para seres humanos que hacen clic entre páginas HTML, mientras que *"99.9% of attention is about to be LLM attention"*, y proponía que cada proyecto expusiera un único archivo Markdown pensado para entrar en la ventana de contexto de un modelo. El `CLAUDE.md` que has aprendido a escribir en este capítulo es exactamente esa idea convertida en práctica cotidiana: documentación diseñada para el lector que de verdad la va a consumir, es decir, el agente.

`CLAUDE.md` es la mitad **estática** de la memoria persistente de Claude Code: la escribes tú y contiene las reglas. Pero existe también una mitad **dinámica** que Claude alimenta por sí solo con el tiempo: Auto Memory, introducida en la v2.1.32, gestionable con `/memory` desde la v2.1.59 y tratada en la segunda parte de este capítulo.

---

### 7.7 Auto Memory: qué es y qué cambia

La idea es sencilla: sin memoria persistente cada sesión parte de cero, y la corrección que das hoy hay que repetirla mañana. Auto Memory, el **diario de aprendizaje** que acompaña al contrato estático de `CLAUDE.md`, cierra este bucle: cuando una corrección tuya se repite, Claude anota de forma autónoma la regla y la vuelve a aplicar en las sesiones siguientes.

Claude no guarda algo en cada sesión: decide según un criterio interno, es decir, si la información será útil en conversaciones futuras. La documentación, a 1 de octubre de 2026, distingue cuatro tipos de memorias, registrados en el campo `type` del frontmatter de cada archivo:

- `user`: tu rol, tus competencias y tus preferencias de trabajo;
- `feedback`: las correcciones que le das a Claude y los enfoques que confirmas;
- `project`: el trabajo en curso, los plazos y las decisiones que Claude no puede deducir del código ni del historial git;
- `reference`: dónde encontrar información externa al proyecto, como un issue tracker o un dashboard.

Igual de útil es saber qué **no** se guarda: todo lo que Claude puede deducir del codebase, como arquitectura, rutas de archivos y correcciones de bugs, y todo lo que ya está escrito en tus `CLAUDE.md`. Si quieres que recuerde algo concreto también puedes pedírselo de forma explícita («recuerda que los tests de la API requieren una instancia de Redis local»): la nota acaba en Auto Memory, mientras que para añadirla a `CLAUDE.md` tienes que pedirlo expresamente o modificar el archivo tú mismo. En la práctica el mecanismo funciona mejor con los patrones recurrentes que con los casos aislados.

> **Ejemplo concreto.** Trabajas en un codebase PHP que usa `snake_case` para los nombres de función, mientras que Claude propone al principio `camelCase` (el valor por defecto al estilo JavaScript). Tú corriges una vez, dos, tres, y Auto Memory anota la convención del proyecto; en la cuarta sesión, antes incluso de que abras la boca, Claude ya propone `snake_case` y la corrección explícita deja de ser necesaria: el modelo ha aprendido.

### 7.8 Requisitos y activación

- **Versión mínima**: Claude Code 2.1.59. Compruébala con `claude --version` y actualiza si es necesario.
- **Estado por defecto**: **activa**, no tienes que hacer nada para habilitarla.
- **Comando de gestión**: `/memory` enumera los archivos `CLAUDE.md`, `CLAUDE.local.md` y las demás ubicaciones de memoria de los scopes de usuario y de proyecto, incluidos los archivos aún no creados (seleccionar uno lo crea), permite activar o desactivar Auto Memory y abre la carpeta de las memorias en el editor. Para saber qué archivos se han cargado realmente en la sesión actual el comando adecuado es `/context`.
- **Desactivación persistente**: el interruptor de `/memory` guarda la clave `autoMemoryEnabled` en los ajustes de usuario (`~/.claude/settings.json`); para apagar la función en un solo proyecto basta con poner la misma clave en los settings de ese proyecto:

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Desactivación vía env**: la variable de entorno `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` apaga la función para la sesión en curso, lo que resulta útil en CI/CD o en sesiones puntuales; con el valor `0`, al contrario, la fuerza activa incluso cuando `autoMemoryEnabled: false` o el modo `--bare` la desactivarían. Cuidado con la semántica, que es la opuesta a lo que el nombre da a entender: `0` no significa «no desactivar» sino «forzar activa», así que hay que ponerlo solo cuando de verdad quieras saltarte los ajustes.
- **Mover la carpeta**: el ajuste `autoMemoryDirectory` te permite guardar las memorias en una ruta personalizada, por ejemplo un directorio sincronizado con otro dispositivo a través de la nube o una ubicación cifrada. Se lee desde cualquier scope (usuario, proyecto, local, policy o `--settings`) y acepta una ruta absoluta o que empiece por `~/`; cuando viene de los settings de un repositorio, Claude Code lo aplica con la misma regla de workspace trust prevista para los hooks.

### 7.9 Dónde viven las memorias

Ruta estándar:

- **Linux/macOS**: `~/.claude/projects/<project>/memory/`
- **Windows**: `C:\Users\<tu-usuario>\.claude\projects\<project>\memory\`

El segmento `<project>` se deriva del **repositorio Git**: todos los worktrees y los subdirectorios del mismo repo comparten el mismo directorio de memoria. Fuera de un repo Git se usa la raíz del directorio de trabajo. Pero cuidado: la derivación no pasa por la URL del remote, sino por la identidad local del repositorio, así que dos clones separados del mismo proyecto en rutas distintas mantienen memorias distintas. Si necesitas una memoria compartida entre varias copias, puedes apuntarlas a la misma carpeta con la clave `autoMemoryDirectory` en `settings.json`; la memoria sigue siendo en cualquier caso local a la máquina y no se sincroniza entre equipos ni entornos en la nube.

Desde la v2.1.234, además, la variable de entorno `CLAUDE_CODE_PROJECT_DIR_NAME`, configurada junto a `CLAUDE_CONFIG_DIR`, fija el nombre de la carpeta `<project>` con independencia del repositorio en el que lances Claude, de modo que todos los proyectos iniciados con ese directorio de configuración compartan una única memoria. Las memorias, por último, quedan excluidas de la limpieza periódica de los transcripts regulada por `cleanupPeriodDays`: permanecen hasta que las modifiques o las borres tú, o hasta que lo haga Claude.

### 7.10 Anatomía de la carpeta memory

Dentro de `memory/` no hay un único archivo, sino un **índice** acompañado de **un archivo por cada memoria** (los topic files).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← índice (una línea por memoria)
├── user_role.md           ← una memoria
├── feedback_testing.md    ← una memoria
└── ...                    ← otros topic files creados por Claude
```

- **`MEMORY.md`** es el índice. Se carga **en cada sesión**, pero con un doble tope: las **primeras 200 líneas** o los **primeros 25 KB**, según cuál de los dos umbrales se alcance antes; todo lo que queda más allá no entra en el contexto al arrancar. Es el propio Claude quien mantiene conciso el índice, trasladando las notas de detalle a los topic files: cuando el archivo se acerca a uno de los límites Claude Code le recuerda que lo acorte (una línea por entrada, entradas obsoletas fusionadas o eliminadas), y si lo supera la escritura se completa igualmente, pero Claude recibe un error que le pide reescribir el índice, porque la parte sobrante se perdería en la siguiente carga.
- **Topic files** (`user_role.md`, `feedback_testing.md`, etc.) no se cargan al arrancar: Claude los lee **bajo demanda**, con las herramientas normales para archivos, cuando necesita la información. Pueden ser tan largos como se quiera sin saturar el contexto de la sesión.

Desde la v2.1.214, cuando Claude escribe una memoria que empieza con un frontmatter YAML, Claude Code registra en ella la hora de escritura en el campo `modified` (un timestamp ISO 8601), lo que permite, a ti y a Claude, valorar lo reciente que es una información; el campo se añade en la siguiente escritura también a los archivos creados con versiones anteriores, pero nunca a un archivo sin frontmatter.

Esta es la **diferencia técnica clave respecto a CLAUDE.md**, que en cambio se lee siempre entero (hasta 4 MiB; un archivo más grande se salta). Auto Memory está diseñada para **escalar**: puedes acumular conocimiento con el tiempo sin pagarlo en tokens en cada sesión.

### 7.11 Auto Memory y subagents

Los subagents (ver capítulo 12) no reciben la Auto Memory de la sesión principal, con la excepción de los forks, que heredan la conversación del padre. Pueden, sin embargo, mantener una memoria **propia**, separada de la de la sesión principal, activada con el campo `memory` en el frontmatter de su definición; el valor fija el scope y, por tanto, la carpeta:

- `user`: `~/.claude/agent-memory/<nombre-agent>/`, para lo que el subagent debe recordar en todos los proyectos;
- `project`: `.claude/agent-memory/<nombre-agent>/`, para un conocimiento específico del proyecto y compartible a través de git;
- `local`: `.claude/agent-memory-local/<nombre-agent>/`, para un conocimiento específico del proyecto que no se versiona.

Con la memoria activa el system prompt del subagent incluye las instrucciones para gestionarla y las primeras 200 líneas (o 25 KB) de su `MEMORY.md`, y las herramientas Read, Write y Edit se habilitan automáticamente. Es una posibilidad pensada para los subagents especializados que ejecutan tareas recurrentes, por ejemplo un agent de code review que aprende con el tiempo el estilo de revisión preferido, sin contaminar la memoria del trabajo general. Si Auto Memory está apagada, el campo `memory` no tiene efecto. Un campo afín, pero de signo opuesto, es `omitClaudeMd` (desde la v2.1.271): puesto a `true`, arranca el subagent sin los `CLAUDE.md` de usuario, de proyecto y locales (los de managed policy permanecen), y es útil cuando todo lo que necesita le llega del prompt de delegación.

### 7.12 Cuándo desactivarla

Los archivos de Auto Memory se quedan en tu equipo y no se sincronizan entre máquinas (ver [sección 7.9](#79-dónde-viven-las-memorias)); su contenido, sin embargo, cuando se carga en una sesión entra en el contexto y viaja hacia la API junto con el resto de la conversación, como cualquier prompt. El posible uso de los datos para el entrenamiento no depende de Auto Memory sino de los términos de tu cuenta: en los planes Free, Pro y Max decide el ajuste de privacidad de la cuenta, mientras que en los planes comerciales (Team, Enterprise, API y plataformas de terceros) Anthropic declara que no entrena los modelos generativos con el código y los prompts enviados a Claude Code, salvo adhesión explícita a programas como el Development Partner Program (página *Data usage* de la documentación, a 1 de octubre de 2026). La desactivación es, por tanto, sobre todo una cuestión de **control local** en escenarios concretos:

- **Codebases con datos sensibles**: si en el chat aparecen fragmentos de datos reales (PII, secretos, datos clínicos), prefieres no dejar rastro ni siquiera en un archivo local que podría copiarse en un backup, sincronizarse en otro sitio o ser leído por quien tenga acceso físico a la máquina.
- **Proyectos regulados**: en los ámbitos de la sanidad, las finanzas o el RGPD, algunas políticas de empresa prohíben cualquier forma de memoria persistente fuera de los sistemas controlados. Desactivar Auto Memory es la opción segura para seguir cumpliendo la normativa.
- **Sesiones exploratorias**: estás probando un enfoque que probablemente abandonarás y no quieres que Claude aprenda patrones de una solución transitoria para volver a proponértelos en el futuro como si fueran reglas consolidadas.

En caso de duda, empieza con la función activa y desactívala por sesión o por proyecto cuando haga falta.

### 7.13 CLAUDE.md frente a Auto Memory: cuándo usar cada uno

| **Aspecto** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Quién lo escribe | Tú | Claude |
| Qué contiene | Instrucciones y reglas | Aprendizajes y patrones surgidos al trabajar |
| Scope | Proyecto, usuario, organización | Por repositorio (una única carpeta, compartida entre los worktrees) |
| Cargado en sesión | Siempre, entero (los de los subdirectorios bajo demanda) | `MEMORY.md` siempre (primeras 200 líneas o 25 KB), topic files bajo demanda |
| Contenido típico | Stack, convenciones, comandos, reglas inquebrantables | Comandos de build recurrentes, matices de estilo, errores ya corregidos |

**Patrón recomendado**: usa `CLAUDE.md` para las **reglas inquebrantables**, es decir, las cosas que no quieres renegociar cada vez, y deja a Auto Memory los **matices** que surgen al trabajar. Si te das cuenta de que una memoria aprendida es importante y estable, **promuévela** trasladándola a mano a `CLAUDE.md`. Desde ese momento es una regla contractual, y ya no solo una observación que Claude podría olvidar si revisa el archivo.

> Para quien ya conoce la distinción, existe una tercera vía complementaria: **`CLAUDE.local.md`**, un archivo Markdown manual como `CLAUDE.md`, cargado junto a él y leído en último lugar dentro de su directorio. Lo escribes tú y es específico de tu copia local: es útil para las preferencias personales de un dev concreto en un proyecto compartido (la URL de tu sandbox, los datos de prueba preferidos, las rutas de herramientas locales), sin imponérselas al equipo. Tres cautelas:
>
> - **git**: **no queda excluido de git automáticamente**, hay que añadirlo a mano al `.gitignore` (con `CLAUDE_CODE_NEW_INIT=1`, elegir la opción personal de `/init` lo hace por ti);
> - **worktrees**: si trabajas con varios worktrees del mismo repositorio, un `CLAUDE.local.md` ignorado por git existe solo en el worktree en el que lo creaste, y para compartir instrucciones personales entre worktrees conviene importar un archivo desde la home (`@~/.claude/instrucciones-proyecto.md`);
> - **`AGENTS.md`**: en un proyecto que se apoya en `AGENTS.md`, su mera presencia hace que Claude deje de leer `AGENTS.md`, salvo que configures **Project instructions** en `claude-md-and-agents-md`.

**Alternativa de la comunidad: `claude-mem`.** Es un **plugin** de Claude Code (no una skill suelta: ver cap. 14 para la distinción) que aborda el mismo problema de la continuidad del contexto con un enfoque filosóficamente opuesto. En lugar de aprendizajes declarativos escritos por Claude en archivos Markdown legibles, `claude-mem` registra automáticamente los transcripts de sesión, los comprime semánticamente a través de la API de Anthropic y los indexa en un almacenamiento híbrido (SQLite + FTS5 + Chroma vector DB). El resultado es una memoria automática, consultable y opaca, útil si trabajas en muchas sesiones y necesitas un semantic recall transversal del tipo «¿esto ya lo hemos resuelto?». El sistema está muy maduro en cuanto a funcionalidades, pero trae consigo trade-offs nada triviales: licencia **AGPL-3.0** (problemática para proyectos cerrados), un único mantenedor, worker HTTP local en el puerto 37777 (superficie de ataque que hay que evaluar) y la naturaleza binaria del almacenamiento, que no se versiona en git. Para el enlace al repo ver el Anexo B. El libro recomienda el sistema nativo por defecto; `claude-mem` solo merece evaluarse cuando la búsqueda transversal entre sesiones es una necesidad concreta y los trade-offs se aceptan conscientemente.

---

> ← [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) | [Índice](README.md) | [8. Gestión del contexto](08-contexto.md) →
