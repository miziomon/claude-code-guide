# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins: paquetes distribuibles](14-plugins.md) | [Índice](README.md) | [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) →

---

## 15. Workflows avanzados y consejos

Los capítulos anteriores han construido los cimientos conceptuales: comandos, Plan Mode, memoria, contexto, seguridad, skills, plugins, subagents, hooks. Este capítulo es la caja de herramientas: primero cuatro **workflows prácticos** (15.1-15.4) que combinan esos cimientos en escenarios concretos de uso diario, después ocho **consejos** (15.5-15.12) para quien quiera exprimir aún más la herramienta, y por último un panorama (15.13) de las formas en que Claude Code trabaja fuera de una única sesión en el terminal.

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
- Evita las «correcciones rápidas» que suprimen síntomas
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

Tras la aprobación:

```
"Continúa con la Fase 2:
- Escribe los tests de caracterización que fijan el
  comportamiento actual
- Ejecútalos y confirma que pasan todos
- Haz un commit con el mensaje 'test: caracterización previa al refactoring'"
```

Y después:

```
"Fase 3 — refactoring incremental:
- Extrae una responsabilidad cada vez
- Tras cada extracción, ejecuta los tests
- Si falla aunque sea UN solo test, detente y pregunta"
```

### 15.4 Auditoría de rendimiento

```
Prompt: "Analiza el build de producción e identifica los 5 problemas
de rendimiento de mayor impacto. Para cada uno:
- Archivos y líneas implicados
- Impacto estimado (ms, KB, peticiones HTTP)
- Fix propuesto
- Complejidad del fix (baja/media/alta)

Ordena por relación impacto/complejidad. No modifiques nada."
```

Los consejos que siguen (15.5-15.12) son trucos sueltos, para usar a discreción cuando se presente la ocasión.

### 15.5 Vim mode

Si vienes de Vim, activa el modo en `/config` → Editor mode (el antiguo comando `/vim` se eliminó en la v2.1.92): tendrás la navegación con `hjkl` y los comandos `d`, `y`, `p`, etc. Merece la pena aclarar el alcance: el modo afecta a la **edición del prompt** que estás componiendo en la caja de entrada, no a los archivos del proyecto, que Claude modifica por su cuenta. Resulta valioso precisamente con los prompts largos y estructurados que esta guía fomenta, donde corregir una palabra en mitad de diez líneas con las flechas es un suplicio y con `b`, `w`, `ciw` es un instante. Si Vim no forma parte de tu vida, ignora este consejo sin remordimientos: los atajos readline por defecto (sección 4.7) ya cubren bien la edición diaria.

### 15.6 Custom slash commands

Puedes crear slash commands personalizados guardando archivos Markdown en `.claude/commands/`: el archivo se convierte en el prompt que Claude ejecuta cuando invocas el comando. Desde que los custom commands confluyeron en las skills (capítulo 10), `.claude/commands/deploy.md` y `.claude/skills/deploy/SKILL.md` producen el mismo `/deploy` y funcionan de la misma manera: el formato de archivo único sigue funcionando y es cómodo para las recetas breves de esta sección, mientras que para los trabajos nuevos la documentación recomienda la skill, que añade una carpeta para los archivos de apoyo y el control sobre quién puede invocarla.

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

- `description`: aparece en el picker `/` y en el listado de los comandos disponibles.
- `allowed-tools`: lista de herramientas que Claude puede usar **sin pedir permiso** en el turno en que invocas el comando; el permiso caduca en el mensaje siguiente. El campo preaprueba pero no restringe: todas las demás herramientas siguen disponibles y siguen las reglas de permiso normales. Para quitar de verdad herramientas mientras el comando está activo se usa `disallowed-tools`.
- `argument-hint`: cadena que se muestra en el picker como sugerencia para el argumento.

#### Ejemplo básico: auditoría de seguridad

```markdown
<!-- .claude/commands/security-audit.md -->
---
description: Auditoría OWASP top-10 para el código PHP del plugin
allowed-tools: Read, Grep, Glob
---
Ejecuta una auditoría de seguridad centrada en:
1. SQL injection en las queries directas
2. XSS en las salidas sin escapar
3. CSRF sin nonce verification
4. Path traversal en las operaciones de filesystem
5. Credenciales hardcoded

Por cada issue encontrada: archivo, línea, severity (low/medium/high/critical),
fix sugerido.
```

#### Receta: `/audit-context` — instantánea del consumo antes de una tarea pesada

```markdown
<!-- .claude/commands/audit-context.md -->
---
description: Snapshot del contexto: tamaño de la config, servidores MCP activos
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

Una advertencia importante sobre el funcionamiento: el modelo **no puede ejecutar** los comandos built-in de la UI como `/context` y `/usage` (del que `/cost` es hoy un alias) desde dentro de un custom command, porque son comandos de la interfaz reservados al usuario (la herramienta Skill permite a Claude invocar skills, custom commands, skills bundled como `/code-review`, del que `/review` pasó a ser un alias en la v2.1.223, y un puñado de built-in explícitos como `/init` y `/security-review`, pero no los comandos de inspección de la sesión). La receta funciona, por tanto, en dos tiempos: lanzas tú `/context` y `/usage`, después invocas `/audit-context` y Claude cruza los datos recién mostrados en pantalla con el tamaño de los archivos de configuración. Es el equivalente de la comprobación preventiva descrita en la [sección 8.4](08-contexto.md#84-el-comando-context-leer-y-actuar), con la síntesis final producida por el modelo.

#### Receta: `/snapshot` — conservar el estado antes de compactar

```markdown
<!-- .claude/commands/snapshot.md -->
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

Desde la sesión: `/snapshot` seguido de `/compact` es la secuencia que conserva los detalles clave sin mantener todo el transcript en el contexto, de modo que la siguiente sesión con `--resume` encuentra el brief listo en `docs/snapshots/`.

> **Slash commands frente a hooks.** Los custom slash commands son **bajo demanda**: los invocas tú cuando hacen falta. Los hooks (cap. 13) son **automáticos**: se disparan con eventos del ciclo de vida sin depender de tu decisión. Por ejemplo, la copia de seguridad del transcript del [Ejemplo E](13-hooks.md#ejemplo-e--copia-de-seguridad-del-transcript-antes-de-compact) en el cap. 13 complementa a `/snapshot`: el hook guarda automáticamente, el slash command produce un resumen legible.

### 15.7 Modo headless para CI/CD

El flag `-p` (print) ejecuta Claude en modo no interactivo, perfecto para pipelines:

```bash
# Ejemplo de GitHub Actions
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

`--output-format json` produce una salida estructurada que los pasos siguientes pueden parsear; si le añades `--json-schema` obtienes un resultado conforme a un esquema preciso, devuelto en el campo `structured_output`, cómodo cuando un paso posterior tiene que leer campos conocidos.

En la CI lo que cuenta es la **reproducibilidad**: el mismo comando debe dar el mismo resultado en cada máquina. El flag `--bare` sirve exactamente para eso, porque se salta el auto-discovery de hooks, skills, plugins, servidores MCP, auto memory y `CLAUDE.md`, dejando a Claude solo las herramientas esenciales y ninguna configuración local que varíe de un puesto a otro. La documentación lo indica como el modo recomendado para scripts y pipelines, destinado a convertirse en el valor por defecto de `-p` en una release futura. Antes de adoptarlo, ten en cuenta dos detalles. El primero es la autenticación: en modo bare Claude Code no lee nunca las credenciales OAuth ni el llavero del sistema, así que el login de la suscripción no vale y hace falta `ANTHROPIC_API_KEY` (o un `apiKeyHelper` pasado con `--settings`), mientras que Amazon Bedrock, Google Cloud Agent Platform y Microsoft Foundry siguen usando sus propias credenciales. El segundo es que desde la v2.1.286 el modo es aún más restrictivo: solo se conectan los servidores MCP indicados en la línea de comandos, el modelo no recibe system reminders, no arrancan tareas en segundo plano y un comando de shell que alcanza el timeout se detiene en lugar de pasar a segundo plano. Por la misma razón de reproducibilidad, en CI conviene fijar el modelo con el ID completo en lugar de un alias (como recuerdan los [flags de CLI esenciales](04-comandos.md#42-flags-de-cli-esenciales)), para que la pipeline no cambie de comportamiento cuando un alias empiece a apuntar a un modelo nuevo.

En GitHub no hace falta escribir a mano el paso con `claude -p`: la action oficial `anthropics/claude-code-action@v1` ejecuta Claude Code dentro de los workflows del repositorio, responde a las menciones `@claude` en issues y pull requests o, si le pasas un `prompt`, se ejecuta automáticamente con cualquier evento, cron incluido. La forma más rápida de configurarla es lanzar `/install-github-app` desde una sesión en el repositorio (solo funciona con repositorios en github.com): el comando instala la GitHub App, guarda como secret una API key (`ANTHROPIC_API_KEY`) o un token de la suscripción (`CLAUDE_CODE_OAUTH_TOKEN`) y prepara la pull request con los archivos del workflow. Para un secret compartido entre varios repositorios la documentación recomienda la API key, porque el token OAuth queda ligado a la suscripción de quien lo ha generado.

>
> **Costes del headless.** Anthropic había anunciado que desde el 15 de junio de 2026 el uso de `claude -p`, del Agent SDK y de la GitHub Action en los planes de suscripción saldría de los límites de la suscripción para cargarse a un crédito mensual Agent SDK separado. El 15 de junio el cambio quedó **suspendido**: a principios de octubre de 2026 (fecha de la última comprobación en la página de soporte citada al final de este cuadro) `claude -p`, el Agent SDK y las apps de terceros siguen cargándose a los límites normales de la suscripción y el crédito anunciado no está disponible; Anthropic ha declarado que comunicará cualquier novedad antes de que entre en vigor. Con una API key, en cambio, se paga por consumo como siempre, y es el camino que la propia Anthropic indicaba para la automatización compartida en producción. Antes de estimar los costes de una pipeline conviene volver a consultar la página de soporte oficial (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Resumen de las sesiones

Si dejas el terminal y vuelves tras unos minutos de inactividad, Claude Code muestra automáticamente un resumen de una línea de lo que ha ocurrido en la sesión, aunque puedes forzarlo en cualquier momento con `/recap`. Según la documentación de octubre de 2026, el recap automático se prepara en segundo plano cuando han pasado al menos tres minutos desde el último turno completado y el terminal no tiene el foco, aparece solo en las sesiones con al menos tres turnos y nunca dos veces seguidas, y se desactiva en `/config` en la entrada **Session recap**; tanto el recap automático como el de `/recap` están limitados a 400 caracteres y en modo no interactivo no aparecen nunca. Precisamente porque es una sola línea, el recap no sustituye al transcript, pero basta para recuperar el hilo, y es valioso en dos escenarios recurrentes: el **context-switching personal**, cuando vuelves de una reunión y ya no recuerdas dónde te habías quedado con el agente, y el **handoff**, cuando tienes que contarle a un compañero (o a ti mismo al día siguiente, quizá mediante `/export`) qué ha pasado en la sesión sin releer el transcript entero.

### 15.9 Checkpoints de Git estratégicos

Antes de tareas arriesgadas, pídelo explícitamente:

> *«Antes de continuar, haz un commit con el mensaje 'checkpoint pre-refactoring' para que tengamos un punto de retorno seguro.»*

Si algo va mal, `git reset --hard` seguido del hash de ese commit te devuelve al punto de partida, descartando todo lo que se ha hecho después (incluidos los cambios sin commit, así que úsalo con conocimiento de causa).

Claude Code tiene además una red de seguridad propia: con cada prompt que inicia un turno guarda un checkpoint de los archivos modificados por sus herramientas de edición, y `/rewind` (alias `/checkpoint` y `/undo`) o `Esc` pulsado dos veces con la caja de entrada vacía abre el menú para restaurar el código, la conversación o ambos. Los checkpoints, sin embargo, no registran los cambios hechos mediante comandos Bash, como un `rm` o un `mv`, y no sustituyen al control de versiones: para las tareas arriesgadas el commit explícito sigue siendo el punto de retorno más fiable.

### 15.10 Fork de la conversación

Desde el menú de rewind de la [sección 15.9](#159-checkpoints-de-git-estratégicos) elige un mensaje anterior: restauras la conversación (y opcionalmente el código) a ese punto y recuperas el prompt original en la caja, listo para reeditarlo. Es útil cuando un prompt no ha dado el resultado esperado y quieres reformularlo, pero la parte posterior de la conversación se rebobina; si la caja contiene texto, el doble `Esc` se limita a vaciarla, guardando el borrador en el historial.

Cuando en cambio quieres probar un camino distinto **sin perder** la conversación tal como está, los comandos que hay que conocer a octubre de 2026 son tres, y desde la v2.1.212 ya no deben confundirse entre sí:

- `/branch` crea una rama de la conversación en este punto y te lleva a ella, conservando la original, que recuperas con `/resume` (desde la línea de comandos el equivalente es `claude --continue --fork-session`).
- `/fork` copia la conversación en una nueva sesión en segundo plano, que ves en la agent view (sección 15.13), mientras tú sigues trabajando aquí; el comando se comporta así desde la v2.1.212.
- `/subtask` confía una tarea lateral a un subagent que hereda la conversación entera y devuelve el resultado a esta sesión: es el comportamiento que `/fork` tenía antes de la v2.1.212.

### 15.11 Orquestación a gran escala: los workflows dinámicos

Los Agent Teams (capítulo 12) coordinan unos pocos agentes que dialogan entre sí; cuando en cambio el trabajo es amplio y paralelizable en muchos frentes, Claude Code puede subir un escalón más con los **workflows dinámicos**. Son scripts de orquestación que el propio modelo genera y ejecuta: en lugar de delegar una tarea a un subagent cada vez, escribe un pequeño programa que lanza decenas de subagents en paralelo, recoge sus resultados y los sintetiza. El script se ejecuta en segundo plano y la sesión sigue respondiendo; sobre todo, los resultados intermedios viven en el script y no en el contexto de la conversación, que por tanto no se hincha.

Hay tres maneras de ponerlos en marcha:

- La palabra clave **`ultracode`** dentro de un prompt inicia un workflow para esa única tarea, sin cambiar los ajustes de la sesión (antes de la v2.1.160 la palabra era `workflow`); pedirlo con palabras, por ejemplo «usa un workflow», también cuenta como petición explícita. La palabra clave solo cuenta en un prompt que tecleas tú: desde la v2.1.210 no inicia nada si llega desde un webhook o desde un comentario de pull request reenviado a la sesión, y quien la encuentre invasiva puede desactivarla en `/config` (entrada Ultracode keyword trigger).
- **Ultracode** como ajuste de sesión deja que Claude decida cuándo una tarea merece un workflow, y planifica uno para cada petición sustancial. Desde la v2.1.284 es un interruptor independiente en el slider de `/effort` (se activa con `Tab`, o con `/effort ultracode on` y `off`): ya no fuerza el effort `xhigh` y permanece encendido en cualquier nivel, mientras que el arranque con `claude --effort ultracode` establece también `xhigh`.
- **`/deep-research <pregunta>`** es un workflow ya listo: distribuye búsquedas web en varias fuentes, las cruza, vota las afirmaciones y devuelve un informe con las citas.

En los planes Pro los workflows dinámicos hay que activarlos antes desde la entrada Dynamic workflows de `/config`. Mientras se ejecutan, **`/workflows`** muestra el avance (fases, agentes activos, tokens gastados) y permite pausarlos o detenerlos.

El tamaño se controla en dos niveles. El primero es una **guideline** que le dice a Claude a cuántos agentes apuntar, y es un consejo, no un techo: `small` (menos de 5 agentes), `medium` (menos de 10), `large` (menos de 50) o `unrestricted`. El valor por defecto es `medium`, cuyo umbral la v2.1.271 bajó de 15 a 10 agentes; desde esa misma versión quien está en un plan Pro parte en cambio de `small`. Se cambia desde la entrada Dynamic workflow size de `/config`, con `/config workflowSizeGuideline=small` o con la clave `workflowSizeGuideline` en un archivo de settings. El segundo nivel son los límites rígidos del runtime: por defecto trabajan en paralelo como máximo dieciséis agentes (menos si la máquina tiene pocas CPU, y desde la v2.1.269 la variable `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` acepta valores de 1 a 256) y una sola ejecución no supera los mil agentes en total. Cuando un workflow planifica más de 25 agentes, o una estimación de más de 1,5 millones de tokens, la línea de avance muestra un aviso `Large workflow`, que no aparece con Ultracode encendido porque activarlo equivale a aceptar las ejecuciones grandes.

La otra cara de la moneda es el coste: una tarea abordada como workflow consume muchos más tokens que la misma petición en una conversación normal, porque pone a trabajar a muchos modelos a la vez. Compensa cuando la escala del problema lo justifica de verdad, por ejemplo una auditoría que atraviesa un monorepo entero, una migración en cientos de archivos o una investigación que exige leer más de lo que cabe en una sola ventana de contexto. Para el cambio puntual y concreto, el agente principal, con algún subagent si hace falta, sigue siendo la opción correcta. Por el mismo motivo Ultracode hay que encenderlo para una sesión de trabajo a gran escala y apagarlo justo después: en la suscripción cada petición consume los límites de sesión y semanales, que con el interruptor encendido se agotan antes. Antes de lanzar un workflow sobre todo el repositorio, la documentación sugiere probarlo en una porción pequeña, una carpeta en lugar del código entero, y mirar en `/workflows` cuántos tokens gasta cada agente.

### 15.12 Dar un objetivo verificable: `/goal`

Hay una manera de decirle a Claude no *qué hacer* sino *cuándo ha terminado*: el comando **`/goal`** fija una condición de finalización y deja que el modelo siga trabajando, turno tras turno, hasta que esa condición se cumpla. Tras cada turno un evaluador, un modelo pequeño y rápido (normalmente Haiku), comprueba si el objetivo se ha alcanzado, de modo que el ciclo no continúa hasta el infinito. El evaluador devuelve uno de tres veredictos: *todavía no* (Claude continúa usando la justificación como guía para el turno siguiente), *alcanzado* (el objetivo se cierra) o *imposible*, cuando juzga que la condición no podrá cumplirse nunca, y también en ese caso el objetivo se cierra por sí solo con la justificación en el transcript. En cualquier momento puedes anularlo con `/goal clear`.

```
/goal todos los tests de test/auth pasan y el lint está limpio
```

Es el complemento natural de los workflows basados en la verificación (escribe un test que falla, después pide que lo haga pasar): en lugar de comprobar tú a cada paso, delegas la comprobación en una condición explícita. Algunos límites que conviene tener presentes: la condición no puede superar los 4.000 caracteres, conviene añadir una cláusula de seguridad del tipo «detente después de N turnos» para las tareas abiertas, y el evaluador juzga solo lo que Claude expone en la conversación, no ejecuta comandos por su cuenta. `/goal` no cambia el modo de permisos: para que los turnos continúen sin ti hace falta el auto mode; de lo contrario Claude se detiene a preguntar como siempre.

El ciclo es más robusto de lo que parece, y conviene saber cómo se comporta cuando algo va mal. Un error que requiere tu intervención (autenticación, crédito agotado, contexto que la compactación no consigue liberar, modelo no disponible) cierra el objetivo con un aviso; los demás errores lo dejan activo, y en las sesiones interactivas desde la v2.1.269 Claude Code reintenta por su cuenta tras una sobrecarga o una conexión caída, hasta tres veces, o pone el objetivo en pausa ante un límite de uso. Si un subagent o un comando en segundo plano siguen en curso, la evaluación se desplaza al turno siguiente, y tras 30 minutos de espera se dispara un *check-in* en el que Claude revisa las tareas en ejecución y detiene las bloqueadas (el intervalo se regula con `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`, y `0` desactiva tanto los check-in como los reintentos automáticos). Se combina bien con los modelos de larga autonomía como Fable 5.1, a los que tiene sentido asignar un objetivo y dejarlos trabajar hasta el resultado.

`/goal` es la forma más simple de lo que la [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering) llama *loop engineering*: en lugar de guiar cada turno, diseñas el ciclo que trabaja sin ti, es decir, la condición de llegada, la verificación que la demuestra y el límite que lo detiene. Los workflows dinámicos de la sección anterior añaden la dimensión paralela, y los loops programados y las sesiones en segundo plano de la sección siguiente lo sacan fuera de la sesión abierta; en todos los casos el trabajo de diseño sigue siendo tuyo, y un ciclo con una condición vaga se ejecuta durante mucho tiempo y consume mucho sin llegar a ninguna parte.

### 15.13 Más allá del terminal: sesiones paralelas, programadas y remotas

Todo el libro, hasta aquí, presupone una sesión abierta en un terminal contigo delante. A lo largo de 2026, sin embargo, Claude Code ha multiplicado los lugares en los que puede trabajar: varias sesiones en paralelo en la misma máquina, prompts repetidos a intervalos, ejecuciones programadas en la nube, sesiones locales pilotadas desde el teléfono. Son herramientas útiles, pero ninguna es gratis: cada sesión adicional consume los límites de la suscripción como una sesión interactiva, y cada nivel adicional de autonomía desplaza el control del momento de la ejecución al momento del diseño. Los datos que siguen son los de la documentación de principios de octubre de 2026, y varias de estas funciones están todavía en research preview.

#### Sesiones paralelas: worktrees y agent view

*En resumen: varias sesiones en la misma máquina, cada una en un worktree aislado, con la agent view para vigilarlas desde un solo terminal.*

El problema de dos sesiones en el mismo repositorio es trivial y concreto: los cambios se pisan unos a otros. La solución es `claude -w <nombre>` (forma larga `--worktree`), que arranca Claude en un git worktree aislado bajo `.claude/worktrees/<nombre>`, es decir, un checkout separado en una rama propia; hace falta al menos un commit en el repositorio. Dos terminales con dos nombres distintos dan dos sesiones que no se tocan.

Para no tener abiertos diez terminales está la **agent view** (en research preview), que se abre con `claude agents`: una pantalla con todas las sesiones en segundo plano, divididas entre las que trabajan, las que esperan una respuesta tuya y las concluidas. Cada prompt tecleado ahí arranca una nueva sesión; con la barra espaciadora echas un vistazo a la última salida y respondes sin entrar, con `Intro` te incorporas a la conversación completa. Desde la shell `claude --bg "<prompt>"` arranca directamente una sesión en segundo plano, mientras que dentro de una sesión `/background` (alias `/bg`) la pasa a segundo plano liberando el terminal y `/fork` manda a segundo plano una copia. Antes de modificar archivos, cada sesión en segundo plano se traslada por sí sola a un worktree propio. Las sesiones sobreviven al cierre del terminal y a la suspensión del equipo, pero se detienen con el apagado, y los worktrees creados por Claude se borran junto con la sesión: haz commit antes de eliminarla. El límite real es otro: diez sesiones en paralelo consumen la cuota unas diez veces más deprisa que una, y tu atención no se multiplica de la misma manera. Más allá de tres o cuatro sesiones, normalmente, el cuello de botella pasa a ser la revisión.

#### Repetir un prompt: `/loop`

*En resumen: el mismo prompt repetido a intervalos mientras la sesión siga abierta.*

`/loop` es una skill bundled que repite un prompt mientras la sesión siga abierta: `/loop 5m comprueba si el deploy ha terminado` lo ejecuta cada cinco minutos; sin intervalo es Claude quien elige cada vez una espera de entre un minuto y una hora, y sin prompt ejecuta un prompt de mantenimiento predefinido (continuar el trabajo pendiente, cuidar la pull request de la rama, hacer limpieza), sustituible por un archivo `.claude/loop.md`. Es la herramienta adecuada para vigilar un build o una review durante unas horas. No es un scheduler: muere con la sesión y las tareas recurrentes caducan de todos modos a los siete días. Se distingue también de `/goal`, que vuelve a lanzar el turno cuando termina el anterior y se detiene cuando se cumple una condición, mientras que `/loop` vuelve a arrancar al vencer un intervalo.

#### Trabajo programado: rutinas y tareas del Desktop

*En resumen: ejecuciones planificadas sin una sesión abierta, en la nube con las rutinas o en local con las tareas del Desktop.*

Para una ejecución que no dependa de una sesión abierta los caminos son dos. Las **rutinas** (en research preview, en los planes Pro, Max, Team y Enterprise) son configuraciones guardadas, con prompt, repositorio y conectores, que se ejecutan en la infraestructura cloud de Anthropic incluso con el portátil cerrado; se crean en claude.ai/code/routines, desde la app de escritorio o desde la CLI con `/schedule`, por ejemplo `/schedule daily PR review at 9am`. Además de la planificación, con un intervalo mínimo de una hora, aceptan triggers vía API y desde eventos de GitHub. La contrapartida es que se ejecutan con autonomía, sin peticiones de permiso, sobre un clon fresco del repositorio y no sobre tus archivos locales, y que todo lo que hacen aparece a tu nombre: commits, pull requests, mensajes en los conectores. Conviene, por tanto, limitarlas a los repositorios y conectores estrictamente necesarios.

Las **tareas programadas del Desktop** son la alternativa local: tienen acceso a tus archivos y a tus herramientas, pero solo arrancan mientras la app está abierta y el equipo está despierto. Al despertar, Desktop recupera una sola ejecución perdida de los últimos siete días, así que una tarea de las nueve puede arrancar a las veintitrés, y el prompt debe preverlo.

#### Pilotar en remoto: Remote Control

*En resumen: una sesión que se ejecuta en tu máquina, seguida y guiada desde el teléfono o el navegador.*

Remote Control conecta claude.ai/code o la app móvil de Claude a una sesión que **sigue ejecutándose en tu máquina**: sistema de archivos, servidores MCP y configuración permanecen en local, y el teléfono o el navegador son solo una ventana. Se arranca con `claude remote-control` (modo servidor), con `claude --remote-control` para una sesión interactiva utilizable también desde el terminal, o con `/remote-control` dentro de una sesión existente. El proceso local solo hace peticiones HTTPS salientes y no abre puertos entrantes. Requiere una suscripción (las API keys no están soportadas), no funciona con Amazon Bedrock, Google Cloud Agent Platform ni Microsoft Foundry ni detrás de un gateway, y presupone que el equipo sigue encendido con el proceso `claude` en ejecución.

#### Sesiones en la nube

*En resumen: una sesión en una máquina virtual de Anthropic, que trabaja sobre un clon del repositorio incluso con el portátil cerrado.*

Una sesión en la nube, en cambio, se ejecuta en una máquina virtual gestionada por Anthropic y continúa incluso con el portátil cerrado. Se arranca desde claude.ai/code (Claude Code on the web), desde la pestaña Code de la app móvil, desde la app de escritorio eligiendo **Cloud** en lugar de **Local**, o desde el terminal con `claude --cloud "<task>"`, que sustituye al antiguo `--remote`, todavía aceptado como alias obsoleto. La máquina clona el remoto de GitHub en la rama actual, no tu checkout, así que los commits locales hay que publicarlos antes. El paso inverso es `claude --teleport` (o `/teleport` dentro de una sesión), que trae al terminal la conversación y la rama de una sesión en la nube; lo contrario, enviar a la nube una sesión local ya iniciada, no es posible. Las sesiones en la nube comparten los límites de uso con el resto de la cuenta y, para clonar y abrir pull requests, requieren GitHub.

#### App de escritorio y Agent SDK

*En resumen: una interfaz gráfica para los mismos mecanismos y una biblioteca para llevar el ciclo agéntico dentro de una aplicación tuya.*

La **app Desktop** (macOS y Windows, Linux en beta) tiene una pestaña Code con sesiones paralelas aisladas, revisión visual de los diffs, vista previa de la aplicación en ejecución y seguimiento de las pull requests: es la opción natural para quien prefiere una interfaz gráfica, y da acceso a los mismos mecanismos descritos arriba. El **Agent SDK**, por último, expone el mismo ciclo agéntico de Claude Code como biblioteca Python y TypeScript, con herramientas, permisos, sesiones y hooks, y sirve cuando el agente tiene que vivir dentro de una aplicación tuya. Para los productos destinados a terceros, salvo aprobación, Anthropic exige la autenticación con API key y no con el login de claude.ai.

| Modalidad | Dónde se ejecuta | Cuándo usarla | Límites principales |
|---|---|---|---|
| `claude -w` | Tu máquina, worktree | Dos o tres tareas paralelas seguidas por ti | Un terminal por sesión |
| Agent view (`claude agents`, `--bg`) | Tu máquina, en segundo plano | Varias tareas independientes que vigilar | Research preview; se detiene con el apagado; cuota multiplicada |
| `/loop` | Sesión abierta | Polling de builds, deploys, PR | Muere con la sesión; caduca a los 7 días |
| Tareas del Desktop | Tu máquina, app abierta | Trabajo recurrente sobre archivos locales | Equipo despierto; recupera una sola ejecución |
| Rutinas (`/schedule`) | Cloud de Anthropic | Trabajo recurrente o por eventos, sin ti | Research preview; clon fresco; ninguna petición de permiso |
| Remote Control | Tu máquina | Seguir desde el teléfono una sesión local | Solo suscripción; equipo encendido |
| Sesión en la nube (`--cloud`) | Cloud de Anthropic | Tareas largas que lanzar y retomar en otro sitio | Requiere GitHub; consume los límites de la cuenta |
| Agent SDK | Tu proceso | Agentes dentro de una aplicación tuya | Código que escribir y mantener; con la suscripción consume los límites del plan (véase Anexo A, entrada Agent SDK) |

La regla práctica es conservadora: se parte de la sesión interactiva y se pasa a una modalidad más autónoma solo cuando la tarea es repetitiva, verificable y tiene una condición de llegada clara. Si no sabrías escribir el `/goal` de un trabajo, ese trabajo no está listo para ejecutarse de noche en la nube.

---

> ← [14. Plugins: paquetes distribuibles](14-plugins.md) | [Índice](README.md) | [16. Los harness: Claude Code y los otros agentes de programación](16-harness.md) →
