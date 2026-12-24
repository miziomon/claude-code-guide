# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins: paquetes distribuibles](14-plugins.md) | [Índice](README.md) | [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) →

---

## 15. Workflows avanzados y consejos

Los capítulos anteriores han explicado las herramientas una a una: comandos, Plan Mode, memoria, contexto, seguridad, skills, plugins, subagents, hooks. Aquí las juntas. El capítulo tiene tres partes:

- cuatro **workflows prácticos** para el trabajo diario (15.1-15.4);
- ocho **consejos** para trabajar más rápido (15.5-15.12);
- un panorama de las formas en que Claude Code trabaja fuera de una única sesión de terminal (15.13).

### 15.1 Onboarding en un repositorio existente

```
Prompt: "Acabas de ser asignado a este proyecto. Analiza la
estructura e identifica:
1. Patrones arquitectónicos principales (MVC, hexagonal, etc.)
2. Cómo se gestiona la autenticación
3. Dónde están los puntos de integración con servicios externos
4. Convenciones de nombres y estilo
5. Posibles deudas técnicas evidentes

Produce un documento de onboarding en docs/ONBOARDING.md.
No modifiques ningún otro código."
```

**Por qué funciona:**

- Objetivo claro con lista numerada
- Salida concreta (un archivo en una ubicación conocida)
- Restricción explícita («no modifiques nada más»)

### 15.2 Caza de bugs con TDD

```
Prompt: "Bug report: cuando un usuario con rol 'editor' intenta
modificar un post 'private', recibe un error 500. Log adjunto:
[pega el log].

Workflow requerido:
1. Activa Plan Mode y analiza el código implicado
2. Escribe PRIMERO un test que reproduzca el bug (debe fallar)
3. Corrige el bug con el cambio MÍNIMO necesario
4. Verifica que el test pasa
5. Ejecuta la suite completa para descartar regresiones"
```

**Por qué funciona:**

- Fuerza un enfoque TDD disciplinado
- Evita las «correcciones rápidas» que esconden el síntoma
- El test escrito antes se convierte en documentación del bug

### 15.3 Refactorización segura

```
Prompt: "El módulo includes/class-order-processor.php se ha vuelto
inmanejable (800 líneas, responsabilidades múltiples). Quiero
refactorizarlo.

Fase 1 — CARACTERIZACIÓN (Plan Mode):
- Identifica todas las responsabilidades mezcladas actualmente
- Propón una descomposición en clases más pequeñas
- Enumera los tests que DEBEN existir antes de tocar el código

Detente aquí y espera mi aprobación del plan."
```

Tras tu aprobación:

```
"Continúa con la Fase 2:
- Escribe los tests de caracterización que fijan el
  comportamiento actual
- Ejecútalos y confirma que pasan todos
- Haz un commit con el mensaje 'test: caracterización previa al refactoring'"
```

Y después:

```
"Fase 3 — refactorización incremental:
- Extrae una responsabilidad cada vez
- Tras cada extracción, ejecuta los tests
- Si falla aunque sea UN solo test, detente y pregunta"
```

### 15.4 Auditoría de rendimiento

```
Prompt: "Analiza la build de producción e identifica los 5 problemas
de rendimiento de mayor impacto. Para cada uno:
- Archivos y líneas implicados
- Impacto estimado (ms, KB, peticiones HTTP)
- Fix propuesto
- Complejidad del fix (baja/media/alta)

Ordena por relación impacto/complejidad. No modifiques nada."
```

Los consejos que siguen (15.5-15.12) se pueden leer en cualquier orden.

### 15.5 Vim mode

Si vienes de Vim, activa el modo en `/config` → Editor mode. Tendrás la navegación con `hjkl` y los comandos `d`, `y`, `p` y similares. Solo vale para la **edición del prompt** en la caja de entrada, no para los archivos del proyecto, que Claude modifica por su cuenta.

Es cómodo con los prompts largos y estructurados que esta guía recomienda. Con `b`, `w` y `ciw` corriges una palabra en mitad de diez líneas sin recurrir a las flechas. Si no usas Vim, los atajos readline por defecto (sección 4.7) bastan para el uso diario.

### 15.6 Custom slash commands

Puedes crear slash commands personalizados guardando archivos Markdown en `.claude/commands/`. El contenido del archivo es el prompt que Claude ejecuta cuando invocas el comando.

Los custom commands se han integrado en las **skills** (capítulo 10): `.claude/commands/deploy.md` y `.claude/skills/deploy/SKILL.md` producen el mismo `/deploy`. El archivo único sigue funcionando y es cómodo para recetas breves como las de esta sección. Para los trabajos nuevos la documentación recomienda la skill, que puede tener una carpeta de archivos de apoyo.

#### Estructura de un archivo de comando

```markdown
---
description: Breve descripción que aparece en el picker
allowed-tools: Read, Bash, Glob
argument-hint: "[area-a-analizar]"
---

Aquí va el prompt del comando. Puedes usar $ARGUMENTS para referirte al
argumento opcional que se haya pasado (p. ej. /security-audit src/auth).
```

El **frontmatter YAML** es opcional pero recomendable:

- `description`: aparece en el picker `/` y en la lista de comandos disponibles.
- `allowed-tools`: las herramientas que Claude puede usar **sin pedir permiso** en el turno en que invocas el comando. En el mensaje siguiente el permiso caduca. Las demás herramientas siguen disponibles con las reglas de permiso normales. Para quitar alguna mientras el comando está activo, usa `disallowed-tools`.
- `argument-hint`: la sugerencia para el argumento que se muestra en el picker.

Para leer los argumentos uno a uno usa `$ARGUMENTS[0]`, `$ARGUMENTS[1]`, etc. Las formas breves `$0` y `$1` aceptan una sola cifra.

#### Ejemplo básico: auditoría de seguridad

El archivo es `.claude/commands/security-audit.md`:

```markdown
---
description: Auditoría OWASP top-10 para el código PHP del plugin
allowed-tools: Read, Grep, Glob
---
Ejecuta una auditoría de seguridad centrada en:
1. SQL injection en las consultas directas
2. XSS en las salidas sin escapar
3. CSRF sin nonce verification
4. Path traversal en las operaciones de filesystem
5. Credenciales hardcoded

Por cada issue encontrada: archivo, línea, severity (low/medium/high/critical),
fix sugerido.
```

#### Receta: `/audit-context` — instantánea del consumo antes de una tarea pesada

El archivo es `.claude/commands/audit-context.md`:

```markdown
---
description: "Snapshot del contexto: tamaño de la config, servidores MCP activos"
allowed-tools: Bash, Read
---
El usuario acaba de lanzar /context y /usage: sus salidas son visibles
en la conversación de aquí arriba.

1. Ejecuta wc -l CLAUDE.md .claude/settings.json 2>/dev/null para medir
   el tamaño de los archivos de configuración del proyecto.
2. Si existe, lee la sección mcpServers de .mcp.json y enumera los servidores
   configurados a nivel de proyecto.

Después resume en tres líneas: porcentaje de contexto usado (según los datos
de /context), entradas más pesadas y si hay algo que hacer antes de continuar
(compactar, desactivar un servidor MCP sin usar, etc.).
```

La receta funciona en dos tiempos, porque Claude **no puede ejecutar** por sí solo `/context` y `/usage` (del que `/cost` es un alias). Son comandos de la interfaz, reservados para ti. Primero los lanzas tú y después invocas `/audit-context`. Claude cruza los datos recién mostrados con el tamaño de los archivos de configuración. Es la comprobación preventiva de la [sección 8.4](08-contexto.md#84-el-comando-context-leer-y-actuar), con la síntesis escrita por el modelo.

En cambio, con la herramienta Skill, Claude puede invocar las skills, los custom commands y las skills incluidas como `/code-review`. También puede lanzar unos pocos comandos integrados, por ejemplo `/init` y `/security-review` (para este último puede pedirte confirmación).

#### Receta: `/snapshot` — conservar el estado antes de compactar

El archivo es `.claude/commands/snapshot.md`:

```markdown
---
description: Guarda un brief de la sesión en docs/snapshots/ antes de /compact
allowed-tools: Bash, Write
---
Antes de continuar con /compact o /clear, crea un snapshot textual del
estado actual de la sesión.

1. Enumera los archivos modificados: git diff --name-only HEAD (o git status --short).
2. Resume en un máximo de 10 bullets las decisiones arquitectónicas tomadas, los
   problemas resueltos y las tareas todavía abiertas.
3. Escribe el resumen en docs/snapshots/ con el nombre snapshot-YYYYMMDD-HHMM.md.

El archivo de snapshot sirve como brief para la siguiente sesión que retome
este trabajo con --resume. Mantenlo conciso: 200-300 palabras, bullet points,
sin introducciones.
```

Lanza `/snapshot` y después `/compact`: los detalles importantes quedan en un archivo y el contexto se libera. Cuando retomas con `--resume`, el brief ya está en `docs/snapshots/`. Si el trabajo pasa a otro agente o a otra carpeta, está la skill `handoff` ([sección 10.3.6](10-skills.md#1036-mattpocockskills)).

> **Slash commands frente a hooks.** Los custom slash commands los invocas tú cuando hacen falta. Los hooks (capítulo 13) se disparan solos, con cada evento al que están conectados. Las dos cosas se complementan: el hook del [Ejemplo E](13-hooks.md#ejemplo-e--copia-de-seguridad-del-transcript-antes-de-compact) guarda siempre el transcript, `/snapshot` escribe un resumen legible.

### 15.7 Modo headless para CI/CD

El flag `-p` (print) ejecuta Claude en modo no interactivo, adecuado para pipelines:

```bash
# Ejemplo de GitHub Actions
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

Con `--output-format json` la salida está estructurada y el paso siguiente puede leerla. Si necesitas campos precisos añade `--json-schema`: el resultado sigue el esquema y llega en el campo `structured_output`.

En CI el mismo comando debe arrancar en las mismas condiciones en todas las máquinas. Para eso sirve **`--bare`**, que no carga hooks, skills, plugins, servidores MCP, auto memory ni `CLAUDE.md`. A Claude le quedan las herramientas esenciales. La documentación recomienda este modo para scripts y pipelines, y en el futuro lo convertirá en el valor por defecto de `-p`.

Antes de adoptarlo comprueba dos cosas:

- **Autenticación**: `--bare` no lee las credenciales OAuth ni el llavero del sistema, así que el login de la suscripción no vale. Hace falta `ANTHROPIC_API_KEY`, o un `apiKeyHelper` pasado con `--settings`. Amazon Bedrock, Google Cloud Agent Platform y Microsoft Foundry usan sus propias credenciales, como siempre.
- **Restricciones**: desde la v2.1.286 solo se conectan los servidores MCP indicados en la línea de comandos. El modelo no recibe system reminders y no arrancan tareas en segundo plano. Un comando de shell que alcanza el timeout se detiene.

En CI indica también el modelo con el ID completo, no con un alias (véanse los [flags de CLI esenciales](04-comandos.md#42-flags-de-cli-esenciales)). Así la pipeline no cambia de comportamiento cuando el alias pasa a un modelo nuevo.

En una pipeline nadie puede responder a las peticiones de permiso. Con `--permission-prompts none` todo lo que pediría confirmación se deniega y la ejecución continúa. En cualquier caso, las reglas de permiso y el modo elegido deciden primero.

```bash
claude -p "Actualiza las dependencias y ejecuta los tests" \
       --permission-mode auto --permission-prompts none
```

El **código de salida** le dice al paso siguiente cómo ha ido: `0` si la ejecución termina bien, otro valor si falla. Desde la v2.1.337 `claude -p` sale con `1` también cuando el auto mode no ha podido revisar una acción, así que una pipeline que antes estaba en verde puede fallar. Para volver al comportamiento anterior está `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.

Atención también a las sesiones retomadas con `-p --continue` o `-p --resume`. Si la sesión nació con otra cuenta u otra API key, la ejecución puede detenerse: ocurre, por ejemplo, al pasar de tu equipo a la CI. Si el cambio es intencionado, añade `--allow-account-switch`.

En GitHub no hace falta escribir a mano el paso con `claude -p`: está la **action oficial** `anthropics/claude-code-action@v1`. Ejecuta Claude Code en los workflows del repositorio y responde a las menciones `@claude` en issues y pull requests. Si le pasas un `prompt`, arranca sola con cualquier evento, cron incluido.

Para configurarla lanza `/install-github-app` desde una sesión en el repositorio (solo funciona con github.com). El comando instala la GitHub App y prepara la pull request con los archivos del workflow. También guarda como secret una API key (`ANTHROPIC_API_KEY`) o un token de la suscripción (`CLAUDE_CODE_OAUTH_TOKEN`). Para un secret compartido entre varios repositorios usa la API key, porque el token queda ligado a la suscripción de quien lo ha generado.

>
> **Costes del headless.** Con el login de la suscripción, `claude -p`, el Agent SDK y las apps de terceros consumen los límites normales del plan. Anthropic había anunciado un crédito mensual separado a partir del 15 de junio de 2026, pero ese día **suspendió** el cambio. Con una API key pagas por consumo.
>
> Desde el 7 de octubre de 2026 los planes Max, Ultra y Team incluyen créditos API mensuales. Cubren también `claude -p` y el Agent SDK, si usas una API key de la Console vinculada al plan (capítulo 2). Los datos están verificados a 22 de diciembre de 2026. Antes de estimar los costes de una pipeline vuelve a consultar la página de soporte oficial (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Resumen de las sesiones

Si dejas el terminal y vuelves al cabo de unos minutos, Claude Code muestra un resumen de una línea de lo que ha ocurrido en la sesión. Con `/recap` lo pides cuando quieras.

El recap automático se prepara en segundo plano. Aparece si han pasado al menos tres minutos desde el último turno, el terminal no tiene el foco y la sesión tiene al menos tres turnos. No sale nunca dos veces seguidas ni en modo no interactivo. Para desactivarlo abre `/config`, entrada **Session recap**. Automático o a petición, está limitado a 400 caracteres.

No sustituye al transcript, pero basta para recuperar el hilo en dos casos:

- **Vuelves de una reunión** y no recuerdas dónde os habíais quedado Claude y tú.
- **Pasas el trabajo a un compañero**, o a ti mismo al día siguiente, y tienes que contar la sesión sin releerla entera. Si hacen falta los detalles, exporta la conversación con `/export`.

### 15.9 Checkpoints de Git estratégicos

Antes de tareas arriesgadas, pídelo explícitamente:

> *«Antes de continuar, haz un commit con el mensaje 'checkpoint pre-refactoring' para que tengamos un punto de retorno seguro.»*

Si algo va mal, `git reset --hard` seguido del hash de ese commit te devuelve al punto de partida. Atención: borra todo lo que vino después, incluidos los cambios sin commit.

Claude Code guarda además sus propios **checkpoints**: uno con cada prompt que inicia un turno, con los archivos modificados por sus herramientas de edición. Para volver atrás usa `/rewind` (alias `/checkpoint` y `/undo`), o pulsa `Esc` dos veces con la caja de entrada vacía. Desde el menú restauras el código, la conversación o ambos.

Los checkpoints, sin embargo, no registran los archivos que solo han tocado comandos Bash, como un `rm` o un `mv`. Para las tareas arriesgadas el commit sigue siendo el punto de retorno más fiable.

### 15.10 Fork de la conversación

¿Un prompt no ha dado el resultado esperado y quieres reformularlo? Abre el menú de rewind de la [sección 15.9](#159-checkpoints-de-git-estratégicos) y elige un mensaje anterior. La conversación vuelve a ese punto (y, si quieres, también el código) y recuperas el prompt en la caja, listo para modificarlo. Lo que venía después sale de la conversación. Si la caja contiene texto, el doble `Esc` solo la vacía y guarda el borrador en el historial.

Para probar un camino distinto **sin perder** la conversación actual hay tres comandos:

- `/branch` crea una rama de la conversación y te lleva a ella. La original se conserva y la recuperas con `/resume`. Desde la línea de comandos el equivalente es `claude --continue --fork-session`.
- `/fork` copia la conversación en una nueva sesión en segundo plano, que ves en la agent view (sección 15.13). Tú sigues trabajando aquí.
- `/subtask` confía una tarea lateral a un subagent que hereda la conversación entera. El resultado vuelve a esta sesión.

### 15.11 Orquestación a gran escala: los workflows dinámicos

Los Agent Teams (capítulo 12) coordinan unos pocos agentes que dialogan entre sí. Si el trabajo es amplio y se divide en muchas partes independientes, Claude Code tiene los **workflows dinámicos**. Son scripts de orquestación que el modelo escribe y ejecuta: lanzan decenas de subagents en paralelo, recogen los resultados y los sintetizan.

El script se ejecuta en segundo plano y la sesión sigue respondiendo. Los resultados intermedios se quedan en el script, así que no llenan el contexto de la conversación.

Puedes iniciarlos de tres maneras:

- **La palabra clave `ultracode`** en un prompt inicia un workflow para esa única tarea. También vale pedirlo con palabras, por ejemplo «usa un workflow». La palabra solo cuenta si la tecleas tú: en un webhook o en un comentario de pull request reenviado a la sesión no inicia nada. Puedes desactivarla en `/config` (entrada Ultracode keyword trigger).
- **La opción Ultracode** deja que decida Claude, que planifica un workflow para cada petición de cierta entidad. Es un interruptor en el slider de `/effort`: se activa con `Tab`, o con `/effort ultracode on` y `off`. No cambia el effort y permanece encendido en cualquier nivel. Solo el arranque con `claude --effort ultracode` fija también `xhigh`.
- **`/deep-research <pregunta>`** es un workflow ya listo. Busca en la web desde varios ángulos, cruza las fuentes, vota las afirmaciones y devuelve un informe con las citas.

En el plan Pro los workflows dinámicos hay que activarlos antes desde la entrada Dynamic workflows de `/config`. Mientras se ejecutan, **`/workflows`** muestra fases, agentes activos y tokens gastados, y permite pausarlos o detenerlos. Desde la v2.1.345 la tecla `p` reanuda también un workflow fallido o detenido. Los agentes que ya habían terminado no vuelven a arrancar.

Para el tamaño hay una **guideline**, un consejo a Claude sobre cuántos agentes usar:

- `small`: menos de 5 agentes, el valor por defecto en el plan Pro;
- `medium`: menos de 10, el valor por defecto en los demás planes;
- `large`: menos de 50;
- `unrestricted`: ninguna indicación.

Se cambia desde la entrada Dynamic workflow size de `/config`, con `/config workflowSizeGuideline=small` o con la clave `workflowSizeGuideline` en un archivo de configuración.

Los **límites rígidos**, en cambio, son dos. En paralelo trabajan como máximo dieciséis agentes, menos si la máquina tiene pocas CPU. La variable `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` cambia este número, de 1 a 256. Una sola ejecución no supera los mil agentes en total.

Si un workflow planifica más de 25 agentes, o supera la estimación de 1,5 millones de tokens, aparece el aviso `Large workflow`. Con Ultracode encendido el aviso no sale, porque al activarlo ya has aceptado las ejecuciones grandes.

Un workflow **consume muchos más tokens** que la misma petición en una conversación normal, porque pone a trabajar a muchos agentes a la vez. Compensa cuando el problema es grande de verdad: la auditoría de un monorepo entero, una migración en cientos de archivos, una investigación que no cabe en una sola ventana de contexto. Para un cambio puntual basta el agente principal, con algún subagent si hace falta.

Enciende Ultracode para una sesión de trabajo a gran escala y apágalo justo después. Con la suscripción cada petición consume los límites de sesión y semanales, que así se agotan antes. Antes de lanzar un workflow sobre todo el repositorio, pruébalo en una sola carpeta. Después mira en `/workflows` cuántos tokens gasta cada agente.

### 15.12 Dar un objetivo verificable: `/goal`

Con **`/goal`** no le dices a Claude *qué hacer*, sino *cuándo ha terminado*. Fijas una condición de finalización y Claude sigue trabajando, turno tras turno, hasta que se cumple.

Después de cada turno un **evaluador**, un modelo pequeño y rápido (normalmente Haiku), da uno de tres veredictos:

- *todavía no*: Claude continúa y usa la justificación como guía para el turno siguiente;
- *alcanzado*: el objetivo se cierra;
- *imposible*: la condición no podrá cumplirse nunca. El objetivo se cierra y la justificación queda en el transcript.

Puedes anularlo en cualquier momento con `/goal clear`. Un ejemplo:

```
/goal todos los tests de test/auth pasan y el lint está limpio
```

Funciona bien con el trabajo basado en tests: escribe un test que falla y después pon como objetivo que pase. Ten presentes cuatro reglas:

- **Longitud**: la condición puede llegar a 8.000 caracteres (4.000 antes de la v2.1.354).
- **Límite de turnos**: para las tareas abiertas añade una cláusula como «detente después de N turnos».
- **Pruebas visibles**: el evaluador juzga solo lo que Claude muestra en la conversación. No ejecuta comandos por su cuenta.
- **Permisos**: `/goal` no cambia el modo en uso. Para que los turnos continúen sin ti hace falta el auto mode; de lo contrario, Claude se detiene a preguntar.

Si un turno termina en **error**, depende del tipo. El objetivo se cierra con un aviso si tienes que intervenir tú: autenticación, crédito agotado, modelo no disponible, contexto que la compactación no consigue liberar. Con los demás errores sigue activo. En las sesiones interactivas Claude Code reintenta por su cuenta hasta tres veces después de una sobrecarga o una conexión caída. Ante un límite de uso, en cambio, pone el objetivo en pausa.

Si un subagent o un comando en segundo plano siguen en curso, la evaluación se aplaza. Tras 30 minutos de espera se dispara un *check-in*: Claude revisa las tareas en ejecución y detiene las bloqueadas. El intervalo se regula con `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`. El valor `0` desactiva tanto los check-ins como los reintentos automáticos.

`/goal` se combina bien con los modelos adecuados para el trabajo autónomo largo, como Fable 5.2. Es la forma más simple de lo que la [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering) llama *loop engineering*. No guías cada turno: diseñas la condición de llegada, la verificación que la demuestra y el límite que detiene el ciclo. Los workflows dinámicos añaden el trabajo en paralelo. Los loops programados y las sesiones en segundo plano de la próxima sección sacan el ciclo fuera de la sesión abierta. Si la condición es vaga, el ciclo da vueltas durante mucho tiempo y consume mucho sin llegar a un resultado.

### 15.13 Más allá del terminal: sesiones paralelas, programadas y remotas

Hasta aquí el libro ha dado por supuesta una sesión abierta en un terminal, contigo delante. Pero Claude Code también trabaja de otras maneras: varias sesiones en paralelo, prompts repetidos a intervalos, ejecuciones programadas en la nube, sesiones locales guiadas desde el teléfono.

Cada sesión adicional consume los límites de la suscripción como una sesión interactiva. Y cuanta más autonomía dejas, más cuenta lo que has decidido antes: prompt, permisos, condición de llegada. Los datos que siguen son los de la documentación a 22 de diciembre de 2026. Varias de estas funciones están todavía en research preview.

#### Sesiones paralelas: worktrees y agent view

*En resumen: varias sesiones en la misma máquina, cada una en un worktree aislado, con la agent view para vigilarlas desde un solo terminal.*

Dos sesiones en el mismo repositorio pueden pisarse los cambios. Para evitarlo está `claude -w <nombre>` (forma larga `--worktree`), que inicia Claude en un **git worktree** aislado bajo `.claude/worktrees/<nombre>`. Es un checkout separado, en una rama propia; hace falta al menos un commit en el repositorio. Dos terminales con dos nombres distintos dan dos sesiones que no se tocan.

Para no tener abiertos diez terminales está la **agent view** (en research preview), que se abre con `claude agents`. Muestra todas las sesiones en segundo plano, divididas entre las que trabajan, las que esperan una respuesta y las que han terminado. Cada prompt que tecleas ahí inicia una nueva sesión. Con la barra espaciadora ves la última salida y respondes sin entrar; con `Enter` abres la conversación completa.

Una sesión puede pasar a segundo plano de tres maneras:

- desde la shell, `claude --bg "<prompt>"` la inicia directamente ahí;
- dentro de una sesión, `/background` (alias `/bg`) la traslada y libera el terminal;
- `/fork` manda a segundo plano una copia.

Antes de modificar archivos, una sesión iniciada en segundo plano (desde la agent view, con `--bg` o con `/fork`) se traslada por sí sola a un worktree propio. La que has trasladado con `/background`, en cambio, sigue modificando los archivos donde ya trabajaba. Además, en un repositorio sin commits todas modifican directamente la carpeta. Las sesiones sobreviven al cierre del terminal y a la suspensión del equipo, pero se detienen al apagarlo.

**Haz commit antes de eliminar una sesión**: su worktree se borra con ella, incluidos los cambios sin commit. Y vigila la cuota: diez sesiones en paralelo la consumen unas diez veces más deprisa que una. Normalmente, con más de tres o cuatro sesiones ya no consigues revisar todo lo que producen.

#### Repetir un prompt: `/loop`

*En resumen: el mismo prompt repetido a intervalos mientras la sesión siga abierta.*

`/loop` es una skill incluida que repite un prompt mientras la sesión siga abierta. Por ejemplo, `/loop 5m comprueba si el deploy ha terminado` lo ejecuta cada cinco minutos.

- **Sin intervalo**, es Claude quien elige cada vez una espera de entre un minuto y una hora. El loop termina cuando un turno acaba sin programar el siguiente.
- **Sin prompt**, ejecuta un mantenimiento predefinido: continúa el trabajo pendiente, cuida la pull request de la rama, hace limpieza. Puedes sustituirlo con un archivo `.claude/loop.md`.

Es adecuado para vigilar una build o una review durante unas horas. Se detiene con la sesión, y las tareas recurrentes caducan de todos modos a los 30 días (7 antes de la v2.1.330). Si el prompt lanza una skill que declara `allowed-tools` o hooks, Claude pide permiso. Para evitarlo añade `Skill(nombre)` a `permissions.allow`.

La diferencia con `/goal` está en lo que inicia el turno siguiente. `/goal` arranca de nuevo en cuanto termina el anterior y se detiene cuando se cumple la condición; `/loop` arranca de nuevo al vencer un intervalo.

#### Llevar adelante una pull request: `/ship` y `/steward`

*En resumen: Claude abre la pull request, la revisa y corrige la CI y los comentarios; el merge lo haces tú.*

`/ship` es una skill incluida que se lanza cuando el cambio está terminado. Hace commit y push, abre la pull request si no existe y la revisa con `/code-review`. Después la **vigila** mientras la sesión siga abierta: corrige las comprobaciones fallidas, resuelve los conflictos y responde a los comentarios de los revisores. `/steward` se salta la review inicial y vigila una pull request ya abierta.

Funcionan en GitHub, GitLab, Bitbucket y Azure DevOps. En GitHub hace falta la CLI `gh` con la sesión ya iniciada. Para que avancen sin ti hacen falta el auto mode y el equipo encendido. La vigilancia dura como máximo 7 días, termina si cierras la sesión y se detiene con `/ship stop`.

Antes de lanzar `/ship` comprueba cuatro cosas:

- **Archivos locales**: puede incluir en el commit todos los cambios pendientes, también los archivos nuevos. Mira `git status` y aparta con `git stash push -u -- <file>` lo que no tenga que ver.
- **Secretos**: los reconoce solo por el nombre del archivo, como `.env`. Una clave escrita dentro de otro archivo acaba en el commit.
- **Merge**: Claude tiene la instrucción de no hacerlo, pero trabaja con tus credenciales. Con el auto-merge activo la pull request puede fusionarse en cuanto pasan las comprobaciones. Desactívalo y protege la rama de destino.
- **Confianza**: durante la vigilancia puede ejecutarse en tu equipo el código de quien escribe en tu rama o en la de destino. Usa los dos comandos solo si te fías de todas esas personas.

#### Trabajo programado: cloud scheduled tasks y tareas del Desktop

*En resumen: ejecuciones planificadas sin una sesión abierta, en la nube con las cloud scheduled tasks o en local con las tareas del Desktop.*

Para una ejecución que no dependa de una sesión abierta hay dos caminos.

Las **cloud scheduled tasks**, que antes se llamaban rutinas, son configuraciones guardadas con prompt, repositorio y conectores. Se ejecutan en la infraestructura en la nube de Anthropic, incluso con el portátil cerrado. Están en research preview en los planes Pro, Max, Ultra, Team y Enterprise. Se crean en claude.ai/code/routines, desde la app de escritorio o desde la CLI con `/schedule` (alias `/routines`), por ejemplo `/schedule daily PR review at 9am`. Se inician a una hora fijada, con un intervalo mínimo de una hora, o bien vía API y por eventos de GitHub.

Trabajan con autonomía, normalmente en auto mode, sobre un clon nuevo del repositorio y no sobre tus archivos locales. Si aun así una acción requiere un permiso, la ejecución espera a que respondas desde su página. **Todo lo que hacen aparece a tu nombre**: commits, pull requests, mensajes en los conectores. Dales solo los repositorios y los conectores necesarios.

Las **tareas programadas del Desktop** son la alternativa local. Tienen acceso a tus archivos y a tus herramientas, pero solo arrancan con la app abierta y el equipo despierto. Al despertar, Desktop recupera una sola ejecución perdida de los últimos siete días. Una tarea de las nueve puede arrancar, por tanto, a las veintitrés, y el prompt debe preverlo.

#### Pilotar en remoto: Remote Control

*En resumen: una sesión que se ejecuta en tu máquina, seguida y guiada desde el teléfono o el navegador.*

Remote Control conecta claude.ai/code o la app móvil de Claude a una sesión que **sigue ejecutándose en tu máquina**. El sistema de archivos, los servidores MCP y la configuración permanecen en local. El teléfono o el navegador muestran la sesión y le envían tus mensajes.

Se inicia de tres maneras:

- `claude remote-control`, en modo servidor;
- `claude --remote-control`, para una sesión interactiva que usas también desde el terminal;
- `/remote-control`, dentro de una sesión existente. `/remote-control off` la desconecta y `/rename` le da un nombre.

El proceso local solo hace peticiones HTTPS salientes y no abre puertos de entrada. El equipo debe seguir encendido, con el proceso `claude` en ejecución. Hace falta una **suscripción**: las API keys no se admiten. No funciona con Amazon Bedrock, Google Cloud Agent Platform o Microsoft Foundry, ni detrás de un gateway.

#### Sesiones en la nube

*En resumen: una sesión en una máquina virtual de Anthropic, que trabaja sobre un clon del repositorio incluso con el portátil cerrado.*

Una sesión en la nube se ejecuta en una máquina virtual gestionada por Anthropic. La inicias desde claude.ai/code (Claude Code on the web), desde la pestaña Code de la app móvil o desde la app de escritorio, eligiendo **Cloud** en lugar de Local. Desde el terminal el comando es `claude --cloud "<task>"`; el antiguo `--remote` es un alias obsoleto.

La máquina clona el **remoto de GitHub** en la rama actual, no tu checkout: antes haz push de los commits locales. En algunos casos, por ejemplo si el repositorio no tiene un remoto, `claude --cloud` sube en su lugar una copia del repositorio local. Para clonar desde un remoto y abrir pull requests hace falta GitHub.

Para traer al terminal la conversación y la rama de una sesión en la nube usa `claude --teleport`, o `/teleport` dentro de una sesión. Desde el terminal lo contrario no es posible: una sesión local ya iniciada no se puede enviar a la nube. Las sesiones en la nube comparten los límites de uso con el resto de la cuenta.

#### App de escritorio y Agent SDK

*En resumen: una interfaz gráfica para los mismos mecanismos y una biblioteca para llevar el ciclo agéntico dentro de una aplicación tuya.*

La **app de escritorio** (macOS y Windows, Linux en beta) tiene una pestaña Code con sesiones paralelas aisladas y revisión visual de los diffs. Muestra también la vista previa de la aplicación en ejecución y el estado de las pull requests. Elígela si prefieres una interfaz gráfica: los mecanismos son los descritos arriba.

El **Agent SDK** es una biblioteca de Python y TypeScript con el mismo ciclo agéntico de Claude Code: herramientas, permisos, sesiones y hooks. Sirve cuando el agente tiene que vivir dentro de una aplicación tuya. Para los productos destinados a terceros, salvo aprobación, Anthropic exige la autenticación con API key y no con el login de claude.ai.

Empieza por la sesión interactiva. Pasa a una modalidad más autónoma solo cuando la tarea es repetitiva, verificable y tiene una condición de llegada clara. Si no sabes escribir el `/goal` de un trabajo, ese trabajo no está listo para ejecutarse de noche en la nube. La tabla compara las modalidades.

| Modalidad | Dónde se ejecuta | Cuándo usarla | Límites principales |
|-----|-----|------|--------|
| `claude -w` | Tu máquina, worktree | Dos o tres tareas paralelas seguidas por ti | Un terminal por sesión |
| Agent view (`claude agents`, `--bg`) | Tu máquina, en segundo plano | Varias tareas independientes que vigilar | Research preview; se detiene al apagar; cuota multiplicada |
| `/loop` | Sesión abierta | Polling de builds, deploys, PR | Se detiene con la sesión; caduca a los 30 días |
| `/ship`, `/steward` | Sesión abierta | Llevar una pull request hasta el merge | Hace commit de los cambios locales; usa tus credenciales; máximo 7 días |
| Tareas del Desktop | Tu máquina, app abierta | Trabajo recurrente sobre archivos locales | Equipo despierto; recupera una sola ejecución |
| Cloud scheduled task (`/schedule`) | Nube de Anthropic | Trabajo recurrente o por eventos, sin ti | Research preview; clon nuevo; actúa en tu nombre |
| Remote Control | Tu máquina | Seguir desde el teléfono una sesión local | Solo suscripción; equipo encendido |
| Sesión en la nube (`--cloud`) | Nube de Anthropic | Tareas largas que lanzar y retomar en otro sitio | GitHub para clonar y abrir pull requests; consume los límites de la cuenta |
| Agent SDK | Tu proceso | Agentes dentro de una aplicación tuya | Código que escribir y mantener; con la suscripción consume los límites del plan (véase el Anexo A, entrada Agent SDK) |

---

> ← [14. Plugins: paquetes distribuibles](14-plugins.md) | [Índice](README.md) | [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) →
