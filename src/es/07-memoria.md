# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) | [Índice](README.md) | [8. Gestión del contexto](08-contexto.md) →

---

## 7. Memoria persistente: CLAUDE.md y Auto Memory

Claude Code tiene dos mecanismos de memoria persistente, que se complementan. **`CLAUDE.md`** contiene las instrucciones que escribes tú. **Auto Memory** contiene los apuntes que Claude toma por su cuenta mientras trabaja contigo.

La primera parte del capítulo (7.1-7.6) trata de `CLAUDE.md`: cómo se genera, qué contiene, cómo se organiza en varios niveles. La segunda (7.7-7.13) trata de Auto Memory.

El archivo `CLAUDE.md` en la raíz del proyecto es el contrato entre tú y Claude. Claude Code lo lee en cada sesión, así no tienes que repetir el contexto cada vez. Es también el lugar adecuado para los prompts que funcionan y que acabas reescribiendo en muchas sesiones (véase el [capítulo 6](06-prompt-engineering.md#6-prompt-engineering-escribir-prompts-eficaces)).

¿Tu repositorio ya está configurado para otros agentes con un archivo `AGENTS.md`? Desde la v2.1.277 Claude Code lo lee como instrucciones de proyecto. Por defecto lo hace solo si en el directorio de trabajo y en los superiores no encuentra `CLAUDE.md`, `.claude/CLAUDE.md` o `CLAUDE.local.md`. Puedes cambiar el comportamiento desde `/config`, en la opción **Project instructions**, por ejemplo para que lea ambos archivos. La comparación entre las convenciones de los distintos harness está en el [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación).

### 7.1 Generar CLAUDE.md con /init

En un proyecto sin `CLAUDE.md`, la forma más rápida de empezar es `/init`. Claude analiza la estructura de carpetas, los archivos de configuración (`package.json`, `composer.json`, `requirements.txt`), el README y los tests. Después genera un borrador con el stack, los comandos principales y las convenciones.

```bash
# Desde la raíz del proyecto
claude
> /init
```

El borrador siempre hay que releerlo y completarlo a mano, por dos razones:

- Claude puede equivocarse con las convenciones cuando el código no es uniforme (p. ej. la mitad del proyecto en camelCase, la otra mitad en snake_case);
- algunas reglas no están escritas en el código y Claude no puede adivinarlas: «aquí no se usa jQuery», «cada endpoint debe tener un esquema Zod», «los tests tocan la base de datos real, nunca mocks».

Si ya existe un `CLAUDE.md`, `/init` no lo sobrescribe, sino que propone mejoras.

Con la variable de entorno `CLAUDE_CODE_NEW_INIT=1` el comando se convierte en un recorrido interactivo. Te pregunta qué elementos preparar (`CLAUDE.md`, skills, hooks), explora la base de código con un subagent y hace preguntas sobre lo que falta. Antes de escribir ningún archivo te muestra una propuesta para que la revises.

`/init` lee también las instrucciones de otras herramientas:

- las reglas de Cursor (`.cursor/rules/` o `.cursorrules`);
- las de Copilot (`.github/copilot-instructions.md`);
- con la variable configurada, también `AGENTS.md` y las reglas de Devin Desktop, antes Windsurf (`.devin/rules/`, `.windsurf/rules/` o `.windsurfrules`), y de Cline (`.clinerules`).

Para una migración más amplia existe `/import`. Copia una sola vez los archivos de instrucciones como `AGENTS.md` al final del `CLAUDE.md` correspondiente, y trae consigo servidores MCP, comandos, subagents y skills.

### 7.2 Qué poner en CLAUDE.md

Una buena estructura incluye:

1. **Descripción del proyecto**: qué es, a quién sirve
2. **Stack tecnológico**: lenguajes, frameworks, versiones
3. **Convenciones de código**: naming, patrones, estilo de los comentarios
4. **Comandos principales**: build, test, lint, deploy
5. **Arquitectura de alto nivel**: carpetas clave, flujo de datos
6. **Qué NO hacer**: antipatrones, reglas inquebrantables

¿Cuándo conviene añadir una línea? La documentación oficial indica cuatro casos:

- Claude comete el mismo error por segunda vez;
- una code review encuentra algo que Claude debería haber sabido;
- repites en el chat una corrección que ya diste en la sesión anterior;
- un compañero nuevo necesitaría la misma información.

Otras recomendaciones, verificadas a 22 de diciembre de 2026:

- **Longitud**: quédate por debajo de las 200 líneas por archivo. Los archivos más largos consumen contexto y Claude los sigue peor. Los procedimientos de varios pasos van en una skill. Las reglas que afectan a una sola parte de la base de código van en una regla con `paths:` (véase la [sección 7.5](#75-claudemd-jerárquicos)).
- **Comentarios HTML**: Claude Code quita los comentarios a nivel de bloque (`<!-- notas para los mantenedores -->`) antes de cargar el archivo. Puedes, por tanto, dejar notas a tus compañeros sin consumir tokens. Los que están dentro de los bloques de código permanecen.
- **Revisión periódica**: `/doctor prompt-audit` (desde la v2.1.283) busca instrucciones escritas para modelos anteriores, referencias a archivos o comandos inexistentes y contradicciones. Revisa `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, reglas, skills, subagents y output styles; desde la v2.1.354, también las memorias guardadas. Aplica los cambios solo si se lo pides.
- **Compactación**: una sección `# Compact instructions` en el `CLAUDE.md` de la raíz del proyecto dice qué conservar cuando `/compact` resume la conversación (véase el [capítulo 8](08-contexto.md#8-gestión-del-contexto)).
- **Idioma**: la documentación no indica ninguno. Yo tengo el mío en italiano, con los términos técnicos en inglés, porque soy yo quien lo relee.

Piensa también en las sesiones en las que no estás. «Si algo no está claro, detente y pregunta» funciona en una sesión interactiva. En un trabajo programado o en segundo plano nadie responde, y Claude corre el riesgo de quedarse parado. Distingue los dos casos:

```markdown
- Si algo no está claro:
  - en una sesión interactiva detente, indica qué
    te confunde y pregunta;
  - en una sesión autónoma (programada, en segundo plano,
    sin nadie delante) declara la hipótesis y continúa,
    salvo para acciones destructivas o irreversibles.
```

Las sesiones que trabajan sin ti están en la [sección 15.13](15-workflows-avanzados.md#1513-más-allá-del-terminal-sesiones-paralelas-programadas-y-remotas).

Para Claude el `CLAUDE.md` es contexto, no una configuración impuesta. Una prohibición sin excepciones va en un hook o en una regla de permisos (capítulos 9 y 13).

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
- `src/` — código fuente JS/SCSS (JSX, SCSS)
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

Claude Code puede leer varios `CLAUDE.md`, de lo general a lo particular. Los archivos se **concatenan** en el contexto y no se sobrescriben: los más específicos llegan los últimos. Pero si dos instrucciones se contradicen, Claude puede elegir una de forma arbitraria. Mantenlas coherentes. El orden de carga es este:

1. archivo de **managed policy**: `/Library/Application Support/ClaudeCode/CLAUDE.md` en macOS, `/etc/claude-code/CLAUDE.md` en Linux y WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` en Windows; lo distribuye el departamento de IT de la empresa, vale para todos los usuarios de la máquina y no se puede excluir
2. `~/.claude/CLAUDE.md`: reglas globales del usuario (o el `CLAUDE.md` de la carpeta indicada por `CLAUDE_CONFIG_DIR`)
3. `<monorepo-root>/CLAUDE.md`: reglas del monorepo
4. `<project>/CLAUDE.md` o `<project>/.claude/CLAUDE.md`: reglas del proyecto concreto, compartidas con el equipo a través de git
5. `<project>/CLAUDE.local.md`: preferencias personales sobre el proyecto (véase la sección 7.13)

Al arrancar, Claude Code carga los `CLAUDE.md` y los `CLAUDE.local.md` del directorio de trabajo y de los superiores, empezando por el más alto (la raíz del sistema de archivos queda excluida). En cada directorio `CLAUDE.local.md` llega después de `CLAUDE.md`.

Los archivos de los **subdirectorios**, en cambio, se cargan bajo demanda, cuando Claude lee, escribe o modifica un archivo de ese subdirectorio. Para ver qué se ha cargado al arrancar usa `/context all`, en el apartado **Memory files**.

#### Reglas globales del usuario (`~/.claude/CLAUDE.md`)

Es tu archivo personal y vale para todos los proyectos que abres desde esta máquina. Lo encuentras en:

- **Linux/macOS**: `~/.claude/CLAUDE.md`
- **Windows**: `C:\Users\<tu-usuario>\.claude\CLAUDE.md`

Contiene las preferencias que no dependen del proyecto: idioma de los comentarios, estilo de las respuestas, herramientas que usas siempre, cosas que no hay que hacer nunca.

Si configuras `CLAUDE_CONFIG_DIR` para usar otra carpeta de configuración, desde la v2.1.347 las instrucciones de `~/.claude` ya no se cargan. Para conservarlas haz dos cosas:

- escribe `@~/.claude/CLAUDE.md` en el `CLAUDE.md` de la nueva carpeta;
- convierte su `rules` en un enlace simbólico a `~/.claude/rules`.

El valor de la variable debe ser una ruta absoluta, porque Claude Code no expande la tilde. En un alias, como el de la [sección 2.8](02-instalacion.md#28-autenticación), la expande la shell.

#### Qué es un monorepo

Un monorepo es un único repositorio Git con varios proyectos relacionados. Por ejemplo, varios plugins de WordPress de la misma empresa, o bien una API, un frontend y una biblioteca compartida.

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

El `CLAUDE.md` del monorepo contiene lo que es común: convenciones de naming, stack base, comandos de build. Los `CLAUDE.md` de los proyectos individuales contienen las reglas que solo valen ahí.

#### Diferencias respecto al proyecto único

En un proyecto aislado los niveles son dos, reglas de usuario y reglas de proyecto. El `CLAUDE.md` del proyecto contiene todo lo que en un monorepo repartirías en dos archivos. Está bien así: los niveles solo sirven para evitar duplicaciones.

#### Ejemplo práctico de tres niveles

Supongamos que desarrollas plugins de WordPress en un monorepo.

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

Cuando abres Claude Code dentro de `plugins/access-control/`, Claude ve los tres niveles juntos. Tú escribes cada regla una sola vez, en el nivel adecuado.

#### Excluir archivos concretos con `claudeMdExcludes`

En un monorepo muy grande, los `CLAUDE.md` de otros equipos, en los directorios superiores, pueden contener instrucciones inútiles para tu trabajo. Con `claudeMdExcludes` te los saltas, indicando rutas o patrones glob que se comparan con la ruta absoluta de los archivos. Pon la clave en `.claude/settings.local.json`, así la exclusión se queda en tu máquina:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

Funciona en todos los niveles (usuario, proyecto, local o managed policy) y los arrays de los distintos niveles se suman. El `CLAUDE.md` de managed policy no se puede excluir.

#### Importar archivos con la sintaxis `@path`

Un `CLAUDE.md` puede incluir otros archivos con la sintaxis `@ruta/del/archivo`. Los archivos importados se cargan en el contexto al arrancar, junto con el `CLAUDE.md` que los cita. Las reglas, verificadas en la documentación a 22 de diciembre de 2026, son estas:

- las rutas pueden ser relativas o absolutas; las relativas parten del **archivo que contiene el import**, no del directorio de trabajo;
- un archivo importado puede importar otros, hasta **cuatro saltos**;
- una ruta con espacios requiere una barra invertida antes de cada espacio (`@Design\ Docs/api.md`); entre comillas no se importa;
- en Windows las rutas se escriben con la barra normal (`@C:/Users/me/docs/api.md`): con las barras invertidas el archivo no se carga;
- los imports dentro de code spans y bloques de código se ignoran: para citar una ruta sin importarla, enciérrala entre backticks.

Un import de proyecto que apunta **fuera del directorio de trabajo**, por ejemplo a la home, se considera externo. La primera vez Claude Code te muestra la lista de archivos y pide la aprobación. Si la rechazas, los imports quedan desactivados y la petición no vuelve a aparecer. La protección existe porque, en un proyecto compartido, el commit de esos archivos puede ser de otra persona. Los imports de tus archivos de usuario, como `~/.claude/CLAUDE.md` y `~/.claude/rules/`, se cargan sin confirmación.

```markdown
Visión general del proyecto en @README.md, comandos npm en @package.json.

# Instrucciones adicionales
- Flujo git: @docs/git-instructions.md
```

Atención: los imports organizan un archivo largo, pero **no reducen el coste en contexto**, porque todo se carga al arrancar. Para ahorrar tokens usa las reglas con `paths:` descritas más abajo.

Los imports son cómodos para compartir las instrucciones con otros harness. Escribe un `CLAUDE.md` que contenga `@AGENTS.md`, seguido solo de las instrucciones para Claude, y mantén un único archivo común (véase el [capítulo 16](16-harness.md#16-los-harness-claude-code-y-los-otros-agentes-de-programación)).

#### Reglas modulares: `.claude/rules/` y `~/.claude/rules/`

En los proyectos más grandes puedes dividir las instrucciones en varios archivos Markdown dentro de `.claude/rules/`, uno por tema (`testing.md`, `api-design.md`). Claude Code lee también las subcarpetas, por ejemplo `frontend/` o `backend/`.

Una regla sin frontmatter se carga al arrancar, con la misma prioridad que `.claude/CLAUDE.md`. Con el campo `paths:` en el frontmatter YAML se vuelve **condicional**. Entra en el contexto solo cuando Claude lee, escribe o modifica un archivo que coincide con uno de los patrones glob:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# Reglas para las API

- Cada endpoint valida la entrada
- Usa el formato estándar de las respuestas de error
```

`paths` es el único campo que Claude Code lee en una regla; los demás se ignoran sin errores. Acepta una lista YAML o una cadena separada por comas. Con las llaves indicas varias extensiones en un solo patrón (`src/**/*.{ts,tsx}`). Es la herramienta más eficaz para mantener corto el `CLAUDE.md` principal: las instrucciones sobre una parte de la base de código no pesan en las demás sesiones.

Las reglas personales, válidas en todos los proyectos, van en `~/.claude/rules/`. Claude Code las carga antes que las de proyecto, pero ninguna de las dos prevalece. Si se contradicen, Claude puede seguir una u otra.

La carpeta de proyecto admite enlaces simbólicos, útiles para compartir las reglas entre varios repositorios. Pero un enlace que apunta fuera del directorio de trabajo cuenta como un import externo. Las reglas enlazadas se cargan solo tras la aprobación, y únicamente si no tienen el campo `paths:`. Para las reglas personales la vía más sencilla sigue siendo `~/.claude/rules/`.

### 7.6 La lección de Karpathy y las cuatro reglas de Forrest Chang

El 26 de enero de 2026 Andrej Karpathy, cofundador de OpenAI y exdirector de IA de Tesla, publicó en X [un hilo](https://x.com/karpathy/status/2015883857489522876) muy citado. Contaba que en pocas semanas su trabajo se había invertido. Antes escribía a mano el 80% del código y dejaba el 20% a los agentes; ahora, al revés. Lo definía como *"easily the biggest change to my basic coding workflow in 2 decades of programming"*.

La parte más útil es el diagnóstico. Los modelos ya no cometen errores de sintaxis, sino *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*. Se equivocan en los conceptos, como un desarrollador junior con prisas.

#### El diagnóstico: tres defectos recurrentes

Los defectos que describe Karpathy son tres:

- **Suposiciones silenciosas.** Los modelos deciden por ti y no verifican (*"they make wrong assumptions on your behalf and just run along with them without checking"*). No piden aclaraciones y no señalan las incoherencias.
- **Over-engineering crónico.** Complican el código y las API, añaden abstracciones y no limpian el código muerto que han generado.
- **Cambios no pedidos.** Modifican o eliminan código y comentarios que «no les gustan» mientras trabajan en otra cosa.

El consejo más citado del hilo es una sola frase: *"Don't tell it what to do, give it success criteria and watch it go"*. Dale a Claude criterios de éxito verificables y déjalo iterar hasta que los cumpla.

#### El archivo de Forrest Chang y las cuatro reglas

Al día siguiente Forrest Chang (nombre real Jiayuan Zhang, fundador de la startup Multica) convirtió el diagnóstico en un `CLAUDE.md` de 65 líneas. Está en el repositorio [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), que el primer día reunió unas 5.800 estrellas y a 22 de diciembre de 2026 tiene unas 243.000. Muchos lo llaman «el CLAUDE.md de Karpathy», pero el archivo es de Chang. Karpathy nunca lo ha avalado públicamente.

Las cuatro reglas, con las fórmulas originales del archivo:

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*): declarar las hipótesis, presentar las interpretaciones alternativas en lugar de elegir una en silencio, pararse y preguntar cuando algo no está claro.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*): ninguna funcionalidad no pedida, ninguna abstracción para código usado una sola vez; si doscientas líneas podían ser cincuenta, se reescriben.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*): nada de refactorizaciones de paso; eliminar los imports y las funciones que los propios cambios han dejado huérfanos, pero no el código muerto preexistente.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*): transformar las peticiones vagas en objetivos verificables. «Añade la validación» se convierte en «escribe los tests para las entradas no válidas, luego haz que pasen».

El archivo de Chang no describe el proyecto: contiene solo **restricciones** sobre el comportamiento de Claude. También es breve, así que cuesta poquísimo contexto. En cambio, demasiadas reglas se diluyen entre sí, como explico en el [capítulo 8](08-contexto.md#8-gestión-del-contexto).

Úsalo como base que adaptar a tu proyecto, junto a las secciones descriptivas vistas en 7.2 y no en su lugar. Las cuatro reglas dicen *cómo* trabaja el agente. El stack, los comandos y la arquitectura solo puedes proporcionarlos tú.

#### Dos notas de método

La primera tiene que ver con los números. Sobre el archivo circulan porcentajes sin metodología ni fuente primaria, como los errores reducidos «del 40% al 3%»: ignóralos.

La segunda tiene que ver con la eficacia. Un `CLAUDE.md` atenúa tendencias que nacen del entrenamiento del modelo, pero no las elimina. Lo que produce el agente hay que releerlo de todos modos.

Ya en [marzo de 2025](https://x.com/karpathy/status/1899876370492383450) Karpathy observaba que casi toda la documentación técnica está escrita para personas que hacen clic entre páginas HTML, mientras que *"99.9% of attention is about to be LLM attention"*. Proponía que cada proyecto tuviera un único archivo Markdown pensado para la ventana de contexto de un modelo. `CLAUDE.md` aplica la misma idea a las instrucciones de proyecto.

---

### 7.7 Auto Memory: qué es y qué cambia

Sin memoria persistente cada sesión parte de cero, y la corrección que das hoy hay que repetirla mañana. Con Auto Memory Claude anota las correcciones que le serán útiles y las vuelve a aplicar en las sesiones siguientes.

Claude no guarda algo en cada sesión: valora si la información servirá en conversaciones futuras. La documentación, a 22 de diciembre de 2026, distingue cuatro tipos de memorias, registrados en el campo `type` del frontmatter de cada archivo:

- `user`: tu rol, tus competencias y tus preferencias de trabajo;
- `feedback`: las correcciones que le das a Claude y los enfoques que confirmas;
- `project`: el trabajo en curso, los plazos y las decisiones que Claude no puede deducir del código ni del historial de git;
- `reference`: dónde encontrar información externa al proyecto, como un issue tracker o un dashboard.

Claude **no guarda** lo que puede deducir de la base de código, como arquitectura, rutas de archivos y correcciones de bugs. Tampoco guarda lo que ya está escrito en tus `CLAUDE.md`.

También puedes pedirle que recuerde algo concreto: «recuerda que los tests de la API requieren una instancia de Redis local». La nota acaba en Auto Memory. Para añadirla a `CLAUDE.md` tienes que pedirlo expresamente o modificar el archivo tú mismo.

> **Ejemplo concreto.** Trabajas en una base de código PHP que usa `snake_case` para los nombres de función, pero Claude propone `camelCase`. Tú lo corriges, y Auto Memory anota la convención. En la sesión siguiente Claude puede proponer `snake_case` sin que lo repitas.

### 7.8 Requisitos y activación

- **Versión mínima**: Claude Code 2.1.59. Compruébala con `claude --version` y actualiza si es necesario.
- **Estado por defecto**: activa, no tienes que hacer nada.
- **Comando de gestión**: `/memory` enumera `CLAUDE.md`, `CLAUDE.local.md` y las demás ubicaciones de memoria, de usuario y de proyecto. Muestra también los archivos que aún no existen: si seleccionas uno, lo crea. Desde aquí activas o desactivas Auto Memory y abres la carpeta de las memorias. Para saber qué archivos se han cargado al arrancar usa, en cambio, `/context all`.
- **Desactivación persistente**: el interruptor de `/memory` guarda la clave `autoMemoryEnabled` en la configuración de usuario (`~/.claude/settings.json`). Para apagar la función en un solo proyecto, configura la misma clave en los settings de ese proyecto:

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Desactivación mediante variable de entorno**: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` apaga la función para esa sesión, útil en CI/CD. Cuidado con el valor `0`: no significa «no desactivar», sino «forzar activa», incluso cuando `autoMemoryEnabled: false` la desactivaría.
- **Mover la carpeta**: `autoMemoryDirectory` guarda las memorias en la ruta que elijas, por ejemplo una carpeta sincronizada o cifrada. Acepta una ruta absoluta o que empiece por `~/` y funciona en cualquier scope (usuario, proyecto, local, policy o `--settings`). Si viene de los settings de un repositorio, se aplica la misma regla de workspace trust prevista para los hooks.

### 7.9 Dónde viven las memorias

Ruta estándar:

- **Linux/macOS**: `~/.claude/projects/<project>/memory/`
- **Windows**: `C:\Users\<tu-usuario>\.claude\projects\<project>\memory\`

El segmento `<project>` se deriva del **repositorio Git**: todos los worktrees y los subdirectorios del mismo repo comparten la misma memoria. Fuera de un repo Git cuenta la raíz del directorio de trabajo.

Atención: cuenta el repositorio local, no la URL del remoto. Dos clones del mismo proyecto en rutas distintas tienen memorias distintas. Para compartirlas, apúntalos a la misma carpeta con `autoMemoryDirectory` en `settings.json`. En cualquier caso, la memoria se queda en tu máquina: no se sincroniza entre máquinas ni entornos en la nube.

Desde la v2.1.234 también puedes elegir tú el nombre de la carpeta `<project>`, configurando `CLAUDE_CODE_PROJECT_DIR_NAME` junto a `CLAUDE_CONFIG_DIR`. Todos los proyectos iniciados con esa configuración comparten entonces una única memoria. Recuerda que con `CLAUDE_CONFIG_DIR` las instrucciones de `~/.claude` ya no se cargan (sección 7.5).

La limpieza periódica de los transcripts, regulada por `cleanupPeriodDays`, no toca las memorias. Permanecen hasta que las modifiques o las borres tú, o lo haga Claude.

### 7.10 Anatomía de la carpeta memory

Dentro de `memory/` hay un **índice**, acompañado de un archivo por cada memoria (los topic files).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← índice (una línea por memoria)
├── user_role.md           ← una memoria
├── feedback_testing.md    ← una memoria
└── ...                    ← otros topic files creados por Claude
```

- **`MEMORY.md`** es el índice y se carga en cada sesión, pero solo las **primeras 200 líneas** o los **primeros 25 KB**, según qué umbral se alcance antes. Cuando el archivo se acerca al límite, Claude Code le recuerda a Claude que lo acorte: una línea por entrada, detalles en los topic files, entradas obsoletas fusionadas o eliminadas. Si lo supera, la escritura se completa, pero Claude recibe un error que le pide reescribir el índice. Desde la v2.1.354 lo ves también tú, con un aviso al arrancar y una línea en `/status`.
- Los **topic files** (`user_role.md`, `feedback_testing.md`, etc.) no se cargan al arrancar. Claude los lee bajo demanda, cuando necesita la información, así que pueden ser largos sin llenar el contexto.

Cuando Claude escribe una memoria con un frontmatter YAML, Claude Code registra la hora en el campo `modified` (desde la v2.1.214). Así es fácil saber, para ti y para Claude, lo reciente que es una información.

El `CLAUDE.md`, en cambio, se lee entero al arrancar (hasta 4 MiB; un archivo más grande se salta). Para los `CLAUDE.md` de los subdirectorios y las reglas con `paths:` el límite es más bajo. Son 150.000 caracteres con los modelos recientes de 1M de tokens, 40.000 con una ventana de 200K. Por encima de ese umbral Claude recibe solo el principio del archivo.

### 7.11 Auto Memory y subagents

Los subagents (véase el capítulo 12) no reciben la Auto Memory de la sesión principal. La excepción son los forks, que heredan la conversación del padre. Pero un subagent puede tener una memoria **propia**: la activas con el campo `memory` en el frontmatter de su definición. El valor decide el scope y la carpeta:

- `user`: `~/.claude/agent-memory/<nombre-agent>/`, para lo que el subagent debe recordar en todos los proyectos;
- `project`: `.claude/agent-memory/<nombre-agent>/`, para un conocimiento del proyecto que se puede compartir a través de git;
- `local`: `.claude/agent-memory-local/<nombre-agent>/`, para un conocimiento del proyecto que no se versiona.

Con la memoria activa el subagent recibe las instrucciones para gestionarla y las primeras 200 líneas (o 25 KB) de su `MEMORY.md`. Claude Code le habilita también las herramientas Read, Write y Edit. Es útil para las tareas recurrentes: un agent de code review, por ejemplo, aprende con el tiempo el estilo que prefieres. Si Auto Memory está apagada, el campo `memory` no tiene efecto.

El campo `omitClaudeMd` (desde la v2.1.271) hace lo contrario. Con el valor `true` el subagent arranca sin los `CLAUDE.md` de usuario, de proyecto y locales; los de managed policy permanecen. Sirve cuando el prompt de delegación ya lo contiene todo.

### 7.12 Cuándo desactivarla

Los archivos de Auto Memory se quedan en tu máquina (véase la [sección 7.9](#79-dónde-viven-las-memorias)). Pero cuando una sesión los carga, su contenido viaja a la API junto con el resto de la conversación.

El uso de los datos para el entrenamiento no depende de Auto Memory, sino de tu cuenta. En los planes Free, Pro, Max y Ultra decide el ajuste de privacidad. En los planes comerciales (Team, Enterprise, API y plataformas de terceros) Anthropic declara que no entrena los modelos generativos con el código y los prompts enviados a Claude Code. La excepción es quien se adhiere a programas como el Development Partner Program (página *Data usage* de la documentación, a 22 de diciembre de 2026).

Desactivarla sirve, por tanto, sobre todo para el control local, en tres casos:

- **Bases de código con datos sensibles**: si en el chat aparecen datos reales (PII, secretos, datos clínicos), mejor no dejar rastro en un archivo. Podría acabar en un backup o leerlo quien tenga acceso a la máquina.
- **Proyectos regulados**: en sanidad, finanzas o en el ámbito del RGPD, algunas políticas de empresa prohíben la memoria persistente fuera de los sistemas controlados.
- **Sesiones exploratorias**: pruebas un enfoque que quizá abandones y no quieres que Claude lo vuelva a proponer en el futuro como una regla.

En caso de duda, empieza con la función activa y desactívala por sesión o por proyecto cuando haga falta.

### 7.13 CLAUDE.md frente a Auto Memory: cuándo usar cada uno

| **Aspecto** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Quién lo escribe | Tú | Claude |
| Qué contiene | Instrucciones y reglas | Aprendizajes y patrones surgidos al trabajar |
| Scope | Proyecto, usuario, organización | Por repositorio (una única carpeta, compartida entre los worktrees) |
| Cargado en sesión | Siempre, entero (los de los subdirectorios bajo demanda) | `MEMORY.md` siempre (primeras 200 líneas o 25 KB), topic files bajo demanda |
| Contenido típico | Stack, convenciones, comandos, reglas inquebrantables | Comandos de build recurrentes, matices de estilo, errores ya corregidos |

Pon en `CLAUDE.md` las **reglas inquebrantables** y deja a Auto Memory los matices que surgen al trabajar. Si una memoria es importante y estable, **promuévela**: trasládala a mano a `CLAUDE.md`. Hay una razón técnica. Desde la v2.1.348 `MEMORY.md` ya no se le presenta a Claude como instrucciones que seguir al pie de la letra. El CHANGELOG indica `CLAUDE.md` como el lugar para las reglas rígidas.

> Existe también **`CLAUDE.local.md`**. Lo escribes tú, como `CLAUDE.md`, pero vale solo para tu copia local, y Claude lo lee el último dentro de su directorio. Sirve para las preferencias personales en un proyecto compartido: URL de tu sandbox, datos de prueba, rutas de herramientas locales. Tres cautelas:
>
> - **git**: no queda excluido automáticamente, añádelo a mano al `.gitignore` (con `CLAUDE_CODE_NEW_INIT=1`, la opción personal de `/init` lo hace por ti);
> - **worktrees**: si git lo ignora, el archivo existe solo en el worktree en el que lo creaste. Para compartir instrucciones personales entre worktrees importa un archivo desde la home (`@~/.claude/instrucciones-proyecto.md`);
> - **`AGENTS.md`**: si el proyecto se apoya en `AGENTS.md`, la presencia de `CLAUDE.local.md` hace que Claude deje de leerlo. Para evitarlo, configura **Project instructions** en `claude-md-and-agents-md`.

**Alternativa de la comunidad: `claude-mem`.** Es un plugin (véase el cap. 14) que aborda el mismo problema de otra manera. Registra automáticamente las llamadas a las herramientas y hace que un segundo agente las resuma. Lo guarda todo en una base de datos SQLite local, con índices semánticos y por palabra clave. Es útil si trabajas en muchas sesiones y quieres poder preguntar «¿esto ya lo hemos resuelto?».

La licencia es Apache 2.0 (a 22 de diciembre de 2026). Antes de instalarlo valora tres cosas:

- un servicio HTTP local queda a la escucha;
- la telemetría anónima y las actualizaciones automáticas están activas por defecto (ambas se pueden desactivar);
- el almacenamiento es binario y no se versiona en git.

Yo empezaría por el sistema nativo, y valoraría `claude-mem` solo si de verdad necesitas buscar entre las sesiones pasadas. El enlace al repo está en el Anexo B.

---

> ← [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) | [Índice](README.md) | [8. Gestión del contexto](08-contexto.md) →
