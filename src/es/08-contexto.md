# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) | [Índice](README.md) | [9. Seguridad, permisos y guardarraíles](09-seguridad.md) →

---

## 8. Gestión del contexto

La ventana de contexto es el recurso más valioso de Claude Code, y el que la mayoría de los usuarios gestiona peor. Entender qué la llena, cómo se degrada cuando está demasiado llena y cómo intervenir antes de que se convierta en un problema es la diferencia entre un uso casual y un uso profesional de la CLI.

### 8.1 Qué es el contexto y por qué importa

El **contexto** es la cantidad total de información que el modelo ve en un solo turno: el system prompt de Claude Code, los archivos `CLAUDE.md` cargados, el historial de la conversación, la salida de las herramientas ejecutadas, el contenido de los archivos leídos, las definiciones de las skills y de las herramientas MCP activas. Todo esto se mide en **tokens**, unidades de texto: un token corresponde a grandes rasgos a 4 caracteres en inglés, algo menos en español.

En Claude Code hay, a 30 de octubre de 2026, dos tamaños de ventana:

- **1.000.000 de tokens**: la ventana nativa de los modelos recientes, es decir, Fable, Sonnet 5 y posteriores, Opus 4.7 y posteriores y Haiku 5.5, que en la API de Anthropic la usan siempre, sin sufijos ni configuraciones (ver 8.7).
- **200.000 tokens**: sigue siendo la ventana de Opus 4.6 y Sonnet 4.6 cuando no se elige la variante `[1m]`, de Haiku 4.5 y de Sonnet 4.5, además de la de los deployments que limitan la ventana, como algunos gateways o la opción `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

Tener una ventana grande no significa tener un rendimiento constante en toda su longitud. Anthropic ha documentado explícitamente un fenómeno llamado **context rot**: a medida que crece el número de tokens, la precisión y la capacidad de recuperación del modelo se degradan. No es un bug: es una consecuencia arquitectónica de la estructura basada en atención de los transformers (relaciones entre pares de tokens que crecen cuadráticamente con el tamaño). En la práctica, un modelo con el contexto al 90% de ocupación **no trabaja como uno fresco al 10%**, aunque la ventana sea la misma.

Esto significa que el contexto hay que tratarlo como un **recurso escaso, no como un cubo de basura**. La buena práctica no es «cargo todo y a ver qué pasa»: es elegir con cuidado qué entra, qué sale y cuándo vaciarlo y empezar de nuevo. Es la disciplina que hoy se llama *context engineering*: la [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering) reconstruye su historia, mientras que la [sección 6.4.4](06-prompt-engineering.md#644-context-engineering-elegir-qué-entra-en-la-ventana) la trata desde el punto de vista de la escritura de prompts.

### 8.2 Qué pesa en el contexto

Una sesión de Claude Code, antes incluso de que escribas el primer prompt, ya ha cargado cierto número de tokens. Saber cuáles son las categorías te ayuda a entender dónde intervenir.

| Categoría | Peso orientativo | Cuándo se carga |
|---|---|---|
| **System prompt** | ~4.200 tokens | Siempre, al arrancar |
| **Environment info** (cwd, SO, shell, git status) | ~280 tokens | Siempre, al arrancar |
| **MCP tools (deferred)** | ~120 tokens (solo nombres, esquemas bajo demanda) | Siempre, al arrancar |
| **MEMORY.md (índice de Auto Memory)** | hasta ~6.500 tokens (máx. 200 líneas / 25 KB) | Siempre, si Auto Memory está activa |
| **CLAUDE.md (jerárquicos)** | depende de la longitud | Siempre, **enteros**, en cada sesión |
| **Skill descriptions** | presupuesto global igual al 1% de la ventana; máx. 1.536 caracteres por skill | Siempre, para las skills que el modelo puede invocar |
| **Reglas con `paths:`** | depende de la longitud | Solo cuando Claude lee un archivo que coincide |
| **Tool results** (archivos leídos, salida de Bash, etc.) | muy variable, a menudo la partida más grande | Dinámicamente, durante el trabajo |
| **Conversation** (tus prompts + respuestas) | variable | Dinámicamente |

> Los valores son orientativos y están tomados de la página [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentación de Claude Code. Varían según la sesión, el modelo y la configuración. Para medir tus valores reales, usa `/context`.

Tres puntos que conviene tener claros:

**1. Los `CLAUDE.md` se cargan enteros en cada sesión.** No hay índices: todo el contenido entra en el contexto. El prompt cache (ver 8.10) reduce su coste en los turnos siguientes, pero no el espacio que ocupan en la ventana. Las instrucciones que afectan solo a una parte del código pueden convertirse en reglas en `.claude/rules/` con un frontmatter `paths:` (ver [sección 7.5](07-memoria.md#75-claudemd-jerárquicos)), que se cargan solo cuando Claude trabaja en los archivos correspondientes. Anthropic recomienda mantener cada `CLAUDE.md` por debajo de las **200 líneas**: por encima, al modelo le cuesta más seguir todas sus instrucciones y además consumes tokens inútilmente. Si te encuentras con un `CLAUDE.md` de 400 líneas, probablemente estás metiendo cosas que deberían estar en skills, en la documentación del proyecto o en `CLAUDE.local.md`.

**2. Las skills instaladas ocupan contexto aunque no se activen.** Es el punto más subestimado. Cada skill activa contribuye al contexto con su **descripción** (necesaria para que el modelo pueda decidir si invocarla). El contenido completo de la skill se carga solo cuando se activa, pero la descripción está siempre ahí. La lista de descripciones tiene un presupuesto global igual al 1% de la ventana de contexto, y cada entrada se trunca a 1.536 caracteres: cuando hay demasiadas skills, Claude Code quita las descripciones empezando por las que menos invocas, dejando solo el nombre, y con la descripción desaparecen las palabras clave que el modelo necesita para elegir la skill correcta. Un usuario con 50 skills instaladas «por si acaso» no agota la ventana, pero hace menos fiable la activación automática que quien tiene 10 bien elegidas. **Instala solo las skills que de verdad usas**: para las demás, valora `disable-model-invocation: true` en el frontmatter (elimina también la descripción del contexto) o, sin tocar el archivo, el ajuste `skillOverrides` con el valor `"name-only"` (solo el nombre) o `"user-invocable-only"` (invocable solo por ti con `/nombre`).

**3. Los tool results son la categoría que explota.** Leer 30 archivos PHP para buscar un patrón puede significar fácilmente más de 50.000 tokens de tool results. Un `npm run build` con salida verbosa, todavía más. Aquí se concentra la mayor parte de la saturación, y aquí es donde los subagents (ver 8.6) marcan la mayor diferencia.

### 8.3 Señales de contexto saturado

Cuando el contexto se acerca al límite, el modelo empieza a comportarse de forma reconocible:

- **«Olvida» cosas dichas antes**: respuestas que ignoran una decisión tomada hace dos turnos o repiten explicaciones ya dadas
- **Respuestas más lentas**: más tokens que procesar significan más tiempo de respuesta
- **Errores «tontos»** que antes no cometía: usa la convención equivocada, cita un nombre de archivo inexistente, propone código incoherente con el resto del proyecto
- **Avisos en la status line** si la has configurado con un indicador de contexto

> **Qué NO hacer cuando ves estas señales.** Seguir «explicando de nuevo» es la reacción instintiva, y es exactamente la equivocada: cada nueva explicación hincha todavía más el contexto. Del mismo modo, repetir el prompt de forma más detallada no ayuda; al contrario, empeora las cosas. El remedio es estructural, no lingüístico: usa `/context`, lee qué pesa, actúa con `/compact` o `/clear`. Ver 8.4 y 8.5.

### 8.4 El comando `/context`: leer y actuar

`/context` es la forma más directa de **ver cuánto contexto estás consumiendo** antes de que el problema se haga visible en el comportamiento del modelo. Puedes lanzarlo en cualquier momento y muestra:

- el **porcentaje de contexto utilizado** sobre el total disponible
- el **desglose por categoría**: system prompt, CLAUDE.md, skills, conversación, archivos leídos, salida de las herramientas

En el terminal la salida real es una **cuadrícula de colores** en la que cada celda representa una porción de la ventana, acompañada de la leyenda de las categorías, de la lista de los archivos `CLAUDE.md` y de memoria cargados y de sugerencias de optimización sobre herramientas pesadas, memoria hinchada y capacidad restante; si la conversación supera la ventana, aparece un aviso que indica cuánto se ha sobrepasado el límite y qué comando libera espacio. En modo fullscreen el detalle por partida se comprime para dejar visible la cuadrícula, y `/context all` lo expande. La línea de las skills indica el tamaño de la lista después de aplicar el presupuesto, es decir, lo que el modelo recibe de verdad.

El ejemplo que sigue es un **esquema simplificado**, no la reproducción de la salida, y sirve solo para razonar sobre las categorías (ventana de 1M, la predeterminada en los modelos actuales):

```
/context

Context usage: 8% (84.000 / 1.000.000 tokens)

  System prompt:           ~4.200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 niveles):   ~2.800 tokens
  Skills (8 activas):      ~3.100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18.000 tokens
  Tool results:           ~54.800 tokens
```

#### Lectura estratégica por categoría

La parte útil es entender **dónde está el peso**, porque determina el remedio adecuado:

- **Tool results hinchado (>50% del total)** → has leído muchos archivos o ejecutado comandos verbosos. Solución: `/compact` resume conservando decisiones y archivos clave y descarta el ruido.
- **Conversation hinchada** → has mezclado demasiadas tareas en la misma sesión, o arrastras aclaraciones viejas que ya no son relevantes. Solución: valora `/clear` si vas a cambiar de tarea.
- **System + CLAUDE.md + Skills altos** → la «tara» de la sesión pesa demasiado y no se resuelve con `/compact` ni con `/clear`, porque es estructural: tienes que revisar cuántas skills tienes activas, cuánto miden tus `CLAUDE.md` y si Auto Memory ha acumulado demasiado en `MEMORY.md`.

#### Umbrales orientativos

> **Nota sobre los números que siguen.** Los porcentajes de esta tabla son empíricos: reflejan la práctica común y la experiencia del autor en sesiones reales con bases de código PHP/JS de tamaño medio. Anthropic no publica umbrales oficiales más allá de la noción genérica de «context rot»: toma estos valores como punto de partida, no como directriz prescriptiva. Si trabajas en monorepos de más de 1M de tokens, en tareas sintéticas o con una pipeline muy particular, tus umbrales útiles serán distintos.

- **Por debajo del 50%**: tranquilo, trabaja con normalidad.
- **50-75%**: empieza a plantearte cerrar la tarea en curso y lanzar `/compact` antes de abrir una nueva.
- **Más del 75%**: es el momento de intervenir, con `/compact` si quieres conservar el hilo o con `/clear` si estás cambiando por completo de tema. Por encima del 85% considera también pasar a un modelo con ventana de 1M (ver 8.7), si la tarea lo justifica.

#### Cuándo lanzarlo

`/context` es especialmente útil en tres momentos:

- **Antes de una tarea pesada**: si estás a punto de pedir un Plan Mode sobre un área grande o una auditoría de muchos archivos, saber que partes del 70% te evita descubrir a mitad de camino que el modelo empieza a olvidar.
- **Cuando notas que el modelo «se ralentiza»**: antes de concluir que «Claude hoy está tonto», comprueba el contexto, porque a menudo solo está saturado.
- **En sesiones largas, por rutina**: incluso sin señales, lanzarlo cada 30-40 minutos te da un control proactivo en lugar de reactivo.

### 8.5 Compresión: `/compact` y `/clear`

Son las dos herramientas principales de compresión. Diferencia importante:

- **`/compact`** comprime la conversación en un resumen, conservando las decisiones y el contexto clave. **Sigues trabajando con el hilo de la conversación**, pero con muchos menos tokens. Ideal a mitad de sesión, cuando has cerrado una fase y estás abriendo otra relacionada.

  Sintaxis opcional para dar un enfoque al resumen:

  ```
  /compact conservando las decisiones de arquitectura
           del refactor de auth y el patrón adoptado
           para el rate limiting
  ```

  Sin instrucciones, Claude decide qué es importante; con instrucciones, le dices tú en qué concentrarse y qué puede tirar sin remordimientos.

- **`/clear`** pone el contexto completamente a cero. **Sesión fresca**, pero `CLAUDE.md`, skills, system prompt y Auto Memory se mantienen (son de sistema, no parte de la conversación). Úsalo cuando cambias por completo de tarea y no necesitas nada de la anterior. Los alias `/reset` y `/new` hacen lo mismo; con `/clear nombre` le das una etiqueta a la conversación anterior, que sigue siendo recuperable con `/resume`.

Ejemplo de flujo típico:

```
[Inicio de la mañana]
> Refactor del módulo auth para usar JWT
[2 horas de trabajo, /context dice 78%]

/compact conservando la decisión de JWT con refresh token rotation

[Apertura de una nueva fase]
> Ahora añade los tests unitarios del nuevo módulo auth

[Tarde, tarea completamente distinta]
/clear

> Actualiza la documentación de la API para reflejar el cambio de endpoint
```

#### Auto-compact: cuando la compactación arranca sola

Si no intervienes, Claude Code compacta automáticamente cuando la conversación se acerca al límite, con el mismo mecanismo de `/compact`, así que una ventana llena no cierra la sesión. El punto en que se dispara depende del modelo y de la configuración: en octubre de 2026 los modelos con ventana nativa de 1M compactan por defecto en torno a los 967.000 tokens, valor indicado en la página [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentación, mientras que Opus 4.6 y Sonnet 4.6 sin `[1m]` compactan en el límite de los 200.000. El problema práctico es que la compactación automática llega cuando quiere, a menudo a mitad de una tarea, y decide por su cuenta qué conservar: por eso conviene anticiparse con un `/compact` dirigido al final de cada fase.

El umbral se puede mover de tres maneras:

- **`/autocompact`** con un valor entre 100K y 1M, por ejemplo `/autocompact 500k`: vale para la sesión actual y para las siguientes, porque se guarda en los ajustes de usuario como `autoCompactWindow`; `/autocompact auto` vuelve al umbral predeterminado del modelo.
- **`--autocompact`** al arrancar, para una sola sesión, sin modificar el ajuste guardado.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, pensada para scripts y entornos en la nube: acepta solo un número entero como `500000` y prevalece sobre el comando, el flag y el ajuste.

Para compactar antes sin cambiar la ventana está `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, un porcentaje que solo puede bajar el umbral; `DISABLE_AUTO_COMPACT=1` desactiva la compactación automática dejando disponible `/compact`, mientras que `DISABLE_COMPACT=1` desactiva las dos.

#### Qué sobrevive a la compactación

La compactación sustituye el historial por un resumen, pero no todo acaba en el resumen. La tabla sintetiza la página [Explore the context window](https://code.claude.com/docs/en/context-window) en octubre de 2026:

| Elemento | Después de la compactación |
|---|---|
| System prompt y output style | Se mantienen invariables |
| `CLAUDE.md` de la raíz y reglas sin `paths:` | Se recargan desde el disco |
| Auto Memory | Se recarga desde el disco |
| Plan escrito en Plan Mode | Se recarga desde el disco |
| Reglas con `paths:` y `CLAUDE.md` de las subcarpetas | Resumidos; vuelven cuando Claude relee un archivo que coincide |
| Archivos leídos o modificados | Se releen los cinco modificados más recientemente; por encima de 5.000 tokens queda solo la ruta |
| Skills invocadas | Se reinyectan, hasta 5.000 tokens por skill y 25.000 en total |
| Lista de las descripciones de las skills | No se reinyecta |
| Contexto añadido por los hooks | Resumido con el resto |

Dos consecuencias prácticas: una regla que deba resistir la compactación hay que moverla al `CLAUDE.md` de la raíz o quitarle el frontmatter `paths:`, y en una skill larga las instrucciones más importantes hay que ponerlas al principio, porque el truncado conserva la parte inicial del archivo. Quien quiera un control más fino puede usar un hook `SessionStart` con matcher `compact` para reinyectar contexto después de cada compactación (ver [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)).

#### Compactar solo una parte y retomar el hilo

Entre `/compact` y `/clear` existen dos herramientas intermedias. La primera es `/rewind`: tras seleccionar un mensaje, las opciones **Summarize from here** y **Summarize up to here** resumen respectivamente la parte posterior o la anterior de la conversación, dejando intacto el resto. La segunda es `/recap` (desde la v2.1.108), que genera un resumen de la sesión de 400 caracteres como máximo para leer en el terminal: no sustituye el historial y por tanto no libera contexto, pero es útil para retomar el hilo después de una pausa, y es la misma función que Claude Code ejecuta por su cuenta cuando vuelves al terminal después de haber estado ausente unos minutos.

### 8.6 Subagents: la estrategia estructural

`/compact` y `/clear` son **remedios reactivos**: actúas cuando el contexto ya está lleno. Los subagents son la herramienta **preventiva**: trabajan de modo que el agente principal no se hinche nunca con cosas que no necesita.

La documentación de Anthropic lo declara explícitamente: los subagents permiten *«preservar el contexto manteniendo la exploración y la implementación fuera de la conversación principal»*. El mecanismo, ya visto en detalle en el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado), es sencillo:

- El agente principal **delega** una tarea concreta a un subagent (integrado, como `Explore`, o personalizado).
- El subagent corre en su propia **ventana de contexto separada**, con herramientas e instrucciones dedicadas.
- Cuando termina, devuelve al agente principal **solo un resumen** del resultado: ni los 30 archivos leídos ni la salida de build de 80 KB, solo el destilado.

Tres casos en los que el patrón rinde más:

- **Búsqueda de patrones en muchos archivos**. Una petición como *«Encuentra todas las funciones PHP que no tienen nonce verification en el plugin»*, si la gestiona el agente principal, significa leer ~50 archivos y tenerlos en el contexto para siempre; delegada a un subagent, significa recibir un resumen de 7 funciones vulnerables con línea y archivo, y nada más.
- **Auditorías masivas**. Code review automática de un plugin entero: tres subagents en paralelo (seguridad, rendimiento, estilo) producen tres resúmenes independientes, y el agente principal los agrega sin ver el detalle de los archivos leídos por cada uno.
- **Exploración de un área desconocida**. Antes de empezar un refactor, confiar a un subagent `Explore` la petición *«entiende cómo está estructurado el módulo de notificaciones»* devuelve un resumen arquitectónico de unos 1.500 tokens, en lugar de 60.000 tokens de archivos de código en el contexto principal.

Una buena heurística: **si te das cuenta de que has leído 30 archivos solo para producir 200 tokens de salida, era un trabajo para un subagent**.

### 8.7 Modelos con ventana de 1M tokens: cuándo pasarse

En los modelos actuales la pregunta «cuándo pasar a 1M» ya no se plantea: la ventana de 1M es la predeterminada en la API y en Claude Code, y el sufijo `[1m]` sigue siendo necesario solo para Opus 4.6 y Sonnet 4.6. Aun así, conviene saber cuándo el millón de tokens cambia de verdad lo que se puede hacer, porque un contexto grande no es gratis en términos de atención del modelo (ver el context rot en la [sección 8.1](#81-qué-es-el-contexto-y-por-qué-importa)). Lo importante es que en la API, desde la generación 4.6 en adelante, **no cuesta más por token**: el precio es idéntico entre 200K y 1M y pagas solo los tokens que usas (única excepción Haiku 5.5, que por encima de 100K tokens de prompt duplica o quintuplica las tarifas).

#### Modelos con 1M nativo (octubre de 2026)

Desde Opus 4.7 en adelante la cuestión casi se ha resuelto sola: en la API de Anthropic todos los modelos recientes funcionan **siempre** con la ventana de 1M, sin sufijos ni configuraciones.

| Modelo | Ventana en Claude Code | Notas |
|---|---|---|
| Fable 5.1, Fable 5 | 1M nativo | Clase superior |
| Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | 1M nativo | `opus` apunta a Opus 5.5 |
| Sonnet 5.5, Sonnet 5 | 1M nativo | `sonnet` apunta a Sonnet 5.5 |
| Haiku 5.5 | 1M nativo | `haiku` apunta a Haiku 5.5; por encima de 100K tokens de prompt cuesta más |
| Opus 4.6, Sonnet 4.6 | 200K, 1M con `[1m]` | En algunos planes requiere créditos de uso |
| Haiku 4.5, Sonnet 4.5 | 200K | Sonnet 4.5 está obsoleto, se retira el 30 de noviembre de 2026 |

#### Sintaxis de activación para los modelos que la requieren

El sufijo `[1m]` sigue siendo la sintaxis oficial, pero solo sirve para Opus 4.6 y Sonnet 4.6 (en los modelos con 1M nativo no tiene efecto):

```bash
# Durante una sesión
/model claude-opus-4-6[1m]

# Al arrancar desde el terminal
claude --model "claude-sonnet-4-6[1m]"

# Variable de entorno (predeterminado para cada nueva sesión)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **Estado actual (verificado el 30 de octubre de 2026 en la [documentación oficial](https://platform.claude.com/docs/en/build-with-claude/context-windows) y en la [configuración de modelos de Claude Code](https://code.claude.com/docs/en/model-config))**: con `[1m]`, Opus 4.6 está incluido en los planes Max, Team y Enterprise, mientras que Sonnet 4.6 requiere créditos de uso en todos los planes de suscripción; en la API de pago por uso los dos son plenamente accesibles. Detrás de un gateway LLM, o en Bedrock, Google Cloud y Foundry, la ventana efectiva depende del deployment: si el gateway se queda en 200K, `/autocompact 200k` evita que Claude Code intente llenar un millón de tokens que el gateway no acepta. Para el estado siempre actualizado, consulta la [tabla oficial de modelos](https://platform.claude.com/docs/en/models/overview).

#### Cuándo tiene sentido pasar a 1M

Escenarios concretos:

- **Auditoría de un plugin con más de 80 archivos PHP** donde hace falta tener junta buena parte del código para razonar sobre patrones cruzados (por ejemplo, todos los puntos donde se accede a la base de datos, mapeados en una sola pasada).
- **Comparación estructurada entre dos ramas grandes** antes de un merge complejo.
- **Migración entre módulos** donde las decisiones en un área dependen de cómo trabajan otras 5-6 áreas del código.
- **Documentación legacy extensa** que quieres mantener completa en el contexto para generar una guía nueva coherente con todo.

#### Cuándo NO hace falta

- **Tareas centradas en pocos archivos** (3-10): con 200K sobra.
- **Depuraciones puntuales** o corrección de un bug aislado.
- **Refactor incremental** donde trabajas función a función.
- **Sesiones exploratorias** donde cambias a menudo de dirección: mejor un `/clear` de vez en cuando que una ventana monstruosa que gestionar.

Incluso con 1M, el [context rot](#81-qué-es-el-contexto-y-por-qué-importa) sigue ahí: la ventana amplia no es una excusa para «meterlo todo dentro», sino una herramienta para escenarios donde de verdad hace falta amplitud, que hay que usar con la misma disciplina que los 200K.

### 8.8 Regla práctica y mentalidad

> Si te das cuenta de que has hecho tres cosas distintas en la misma sesión, probablemente deberías haber usado `/clear` dos veces.

Las sesiones enfocadas producen mejores resultados y consumen menos tokens. El principio que lo sustenta todo: el contexto es **un recurso escaso, no un cubo de basura**. Todo lo que entra tiene que ganarse el sitio.

#### Herramientas de gestión del contexto: dónde están en la guía

La gestión del contexto atraviesa toda la guía, no vive solo aquí. Dónde profundizar:

- **Modelo adecuado para la tarea**: [sección 5.5](05-plan-mode.md#55-opusplan-el-modelo-adecuado-para-cada-cosa) (`opusplan`, elección del modelo)
- **`CLAUDE.md` bien dimensionado**: [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory) (por debajo de las 200 líneas)
- **Auto Memory sin hinchar**: [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory) (`MEMORY.md` como índice, topic files bajo demanda)
- **Skills, solo las que hacen falta**: [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)
- **Subagents como estrategia estructural**: [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)
- **Hooks para reducir el ruido en sesión**: [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code) (por ejemplo, filtros sobre la salida de las herramientas)

### 8.9 Elegir la arquitectura adecuada: tabla de decisión

Los cinco mecanismos de extensión de Claude Code (`CLAUDE.md`, Auto Memory, Skills, Subagents, Hooks) se solapan en los casos de uso, y es fácil acabar preguntándose *«¿cuál uso para qué?»*. Las decisiones de diseño se entrelazan: ¿una convención de código va en `CLAUDE.md` o en una skill? ¿Una automatización va en un hook o en un custom slash command? ¿La exploración de un área desconocida la hace el agente principal o se delega a un subagent? Las secciones siguientes son el mapa unificado.

#### 8.9.1 CLAUDE.md

| Clave | Valor |
|---|---|
| **Caso de uso** | Convenciones, stack, reglas inquebrantables que valen para cada sesión de un proyecto (lenguaje, framework, estructura de carpetas, comandos de build, antipatrones que evitar). |
| **Coste de contexto** | Alto: se carga entero en cada sesión. Mantén el archivo < 200 líneas. |
| **Cuándo usarlo** | Tienes reglas estables que el modelo debe conocer siempre antes de empezar a trabajar. |
| **Límite** | El archivo de proyecto no cubre las preferencias entre proyectos (para esas, `~/.claude/CLAUDE.md` y `~/.claude/rules/`) ni los aprendizajes dinámicos (para esos, Auto Memory). |

**Descripción extendida.** El archivo `CLAUDE.md` es lo primero que Claude lee al abrir una sesión en un proyecto. Contiene las reglas que valen *siempre*: lenguaje de programación y versión, framework en uso, estructura de carpetas esperada, comandos de build y de test, antipatrones que nunca deben entrar en el código. Cada línea es una restricción operativa que Claude debe respetar en cualquier tarea, en cualquier momento.

**Cuándo usarlo.** La prueba práctica es sencilla: ¿esta regla debe valer también la próxima vez que abra Claude Code en este proyecto? Si la respuesta es sí, va en `CLAUDE.md`; si solo vale para la sesión actual o para una sola tarea, va en el chat o en Auto Memory.

**Límite.** El `CLAUDE.md` de proyecto no cubre las preferencias comunes a varios proyectos: para esas están el archivo de usuario `~/.claude/CLAUDE.md` y las reglas personales en `~/.claude/rules/`, que valen para todos los proyectos de la máquina. No sirve para documentación discursiva: es para reglas operativas escuetas, no para tutoriales. Y no se adapta dinámicamente a lo que Claude aprende con el tiempo: es estático por definición.

#### 8.9.2 Auto Memory

| Clave | Valor |
|---|---|
| **Caso de uso** | Aprendizajes que se conservan de una sesión a otra en el mismo repositorio: comandos de build, correcciones que recordar, decisiones que Claude no puede deducir del código. |
| **Coste de contexto** | Bajo: solo se carga `MEMORY.md` (índice, máx. ~6,5K tokens); los topic files van bajo demanda. |
| **Cuándo usarla** | Quieres que Claude aprenda con el tiempo de cómo trabajas, sin repetir las mismas instrucciones en cada nueva sesión. |
| **Límite** | No es un repositorio de documentación: solo reglas y preferencias concisas. Si el índice `MEMORY.md` crece más allá de las 200 líneas hay que podarlo. |

**Descripción extendida.** Auto Memory se organiza en un índice `MEMORY.md` (~6,5K tokens, cargado siempre) y en topic files cargados bajo demanda (ver [sección 7.10](07-memoria.md#710-anatomía-de-la-carpeta-memory)). Claude escribe ahí de forma autónoma cuando aprende algo que merece la pena recordar: una manera tuya de trabajar, una preferencia de estilo, una corrección que has tenido que dar varias veces.

**Cuándo usarla.** Cuando notas que tienes que corregir a Claude sobre lo mismo cada tres sesiones, esa es la señal de que ese aprendizaje debería quedar guardado. A diferencia de `CLAUDE.md`, que escribes tú, Auto Memory recoge lo que Claude aprende por su cuenta, pero queda ligada al proyecto y a la máquina local (ver [sección 7.9](07-memoria.md#79-dónde-viven-las-memorias)). Las preferencias que quieres que valgan en todos los proyectos van, en cambio, en `~/.claude/CLAUDE.md` o en `~/.claude/rules/`.

**Límite.** No es un wiki ni una base de conocimiento: si el índice `MEMORY.md` se acerca al techo de las 200 líneas (o de los 25 KB) cargadas al arrancar, el beneficio se invierte, porque el contexto se vuelve más pesado y lo que excede el umbral ni siquiera se lee. Podar periódicamente las entradas obsoletas es parte del mantenimiento.

#### 8.9.3 Skills

| Clave | Valor |
|---|---|
| **Caso de uso** | Playbook codificado y reutilizable (procedimiento, marco de análisis, patrón de escritura) invocable desde cualquier sesión. |
| **Coste de contexto** | Bajo: la descripción (máx. 1.536 caracteres) entra en una lista con un presupuesto global del 1% de la ventana; el contenido completo solo si se invoca. |
| **Cuándo usarla** | Un procedimiento recurrente que quieres estandarizar o distribuir (`/security-review`, `/simplify`, skills de empresa). |
| **Límite** | Con muchas skills el presupuesto se agota y las descripciones menos usadas se eliminan: 10 skills certeras > 50 «por si acaso». |

**Descripción extendida.** Una skill es un archivo Markdown que el sistema inyecta en el contexto cuando se invoca mediante un slash command (`/nombre-skill`). Puede contener instrucciones detalladas, listas de comprobación, referencias a patrones o frameworks: en la práctica, un «manual operativo» especializado que Claude ejecuta a petición. Las skills pueden orquestar subagents, usar herramientas y producir salidas estructuradas.

**Cuándo usarla.** Tienes un procedimiento que repites a menudo y que quieres ejecutar de forma coherente, o que quieres compartir con el equipo. El coste de escribirla se paga una sola vez; el beneficio de la coherencia se acumula con cada invocación. El caso típico: revisión de seguridad, análisis de rendimiento, refactorización según un estilo acordado.

**Límite.** La descripción de cada skill invocable por el modelo se carga *siempre* en el contexto, con el presupuesto del 1% y el truncado a 1.536 caracteres descritos en la [sección 8.2](#82-qué-pesa-en-el-contexto): el riesgo no es saturar el contexto, sino perder las descripciones de las skills que menos invocas, y con ellas las palabras clave para activarlas en el momento adecuado. Regla práctica: instala solo las skills que uses al menos una vez a la semana.

#### 8.9.4 Subagents

| Clave | Valor |
|---|---|
| **Caso de uso** | Tareas con mucha lectura que hincharían el contexto principal: auditorías, exploración del código, búsqueda de patrones en muchos archivos, análisis comparativos. |
| **Coste de contexto** | Casi cero en el principal: corre en una ventana separada, devuelve solo el resumen. El verdadero ahorro estructural de tokens. |
| **Cuándo usarlo** | Estás a punto de leer más de 20 archivos para producir una salida sintética, o quieres paralelizar 3 auditorías independientes. |
| **Límite** | Mayor latencia (es otra llamada), ningún estado compartido entre subagent y principal (salvo los forks, que heredan la conversación), el resumen puede perder detalles. |

**Descripción extendida.** El subagent es una instancia separada de Claude que opera en una ventana de contexto independiente. El agente principal lo lanza con una tarea precisa, el subagent la ejecuta (lee archivos, navega por el código, construye un análisis) y después devuelve *solo el resultado sintético*. El agente principal no ve ninguno de los archivos que el subagent ha leído, y ese es precisamente el punto: el coste de la lectura masiva no contamina el contexto principal.

**Cuándo usarlo.** Cada vez que estés a punto de meter en el contexto principal más de 10-20 archivos para producir después una salida de pocas líneas. Especialmente eficaz en paralelo: tres subagents que exploran tres áreas del código simultáneamente terminan en menos tiempo y con menos tokens en total que un solo agente principal que las explora en secuencia.

**Límite.** El subagent no comparte estado con el principal (la excepción son los forks, que heredan la conversación: ver [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)): si el agente principal ya ha analizado algo o tiene razonamientos en curso, el subagent no los ve. Y el resumen devuelto puede perder matices que estaban en los archivos originales: si la decisión requiere los detalles, no delegues.

#### 8.9.5 Hooks

| Clave | Valor |
|---|---|
| **Caso de uso** | Automatización determinista sobre eventos del ciclo de vida (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.): formateo, validación, logs, bloqueos de seguridad. |
| **Coste de contexto** | Cero o negativo: a menudo un hook *reduce* el contexto filtrando la salida ruidosa antes de que llegue al modelo. |
| **Cuándo usarlo** | Quieres que algo ocurra **siempre** en respuesta a un evento, con independencia de la decisión del modelo. |
| **Límite** | Es determinista, no semántico: no «entiende», ejecuta. No sustituye a subagents ni a skills cuando hace falta el juicio del modelo. |

**Descripción extendida.** Un hook es un comando de shell (o script) que el sistema ejecuta automáticamente cuando se produce un evento del ciclo de vida de Claude Code: antes de que Claude use una herramienta, después de usarla, cuando el usuario envía un mensaje, cuando termina la sesión. A diferencia de una skill (que Claude *elige* invocar) o de un subagent (que Claude *decide* lanzar), el hook se dispara *siempre*: Claude no tiene voz ni voto.

**Cuándo usarlo.** Cuando la regla es absoluta: tiene que ocurrir siempre, o nunca. `prettier` después de cada `Edit`, comprobación de lint antes de cada `Bash`, bloqueo de patrones de comandos peligrosos: todos son hooks. La certeza de ejecución es la propiedad clave: ningún modelo «olvida» un hook.

**Límite.** Un hook no entiende el contexto: ejecuta su script sin saber *por qué* Claude está usando esa herramienta. No sirve para decisiones semánticas («formatea solo si es un archivo de producción»): para esas hace falta el juicio de Claude, es decir, una skill o una instrucción en `CLAUDE.md`.

**Cómo elegir el mecanismo adecuado.** La cuestión no es elegir «el mejor en absoluto», sino el que ocupa el lugar correcto en la cadena. Tres principios prácticos:

- **`CLAUDE.md` es la base**, no una ambición: si la regla no vale para cada sesión del proyecto, no va ahí.
- **Skills y subagents** trabajan juntos: a menudo una skill orquesta un subagent (por ejemplo, `/security-review` delega en un subagent `Explore` la lectura masiva y después compone el informe).
- **El hook es lateral**: no sustituye a ninguno de los otros cuatro, los *complementa* a coste cero cuando hace falta una acción automática y predecible.

Cuando te das cuenta de que estás repitiendo la misma instrucción tres sesiones seguidas, tienes un candidato para `CLAUDE.md` o Auto Memory. Cuando te das cuenta de que estás leyendo decenas de archivos para producir un resumen, tienes un candidato para un subagent. Cuando te das cuenta de que quieres garantizar que algo *ocurra en cualquier caso*, tienes un candidato para un hook.

### 8.10 Prompt cache y observabilidad del consumo

Claude Code aplica automáticamente el **prompt cache** de Anthropic a cada petición: como en cada turno reenvía el contexto entero, la parte que se ha mantenido idéntica a la petición anterior se relee desde la caché a coste reducido y solo la parte nueva se procesa desde cero. Entender cómo funciona y cómo monitorizarlo te permite trabajar de forma informada en lugar de pagar tokens sin darte cuenta.

#### Cómo funciona el prompt cache

El **prompt cache** es un mecanismo de Anthropic que memoriza el prefijo de una petición, es decir, su parte inicial, para reutilizarlo en las peticiones siguientes sin volver a procesarlo. En la práctica, la primera vez que Claude procesa un bloque de texto largo y estable lo escribe en la caché; en los turnos siguientes ese bloque se relee desde la caché en lugar de retransmitirse y calcularse desde cero.

**Por qué importa económicamente:** la lectura desde la caché cuesta normalmente el **10% del precio normal de los tokens de entrada**, con un ahorro del 90% en el prefijo fijo; en los modelos más recientes el descuento es todavía mayor (5% en Opus 5.5 y Sonnet 5.5, 2,5% en Fable 5.1). También reduce la latencia: los tokens ya procesados se saltan el forward pass del modelo. En una sesión larga con un system prompt voluminoso y muchos servidores MCP activos, la diferencia se nota tanto en el coste como en la velocidad de respuesta.

La correspondencia es exacta y por prefijo: no existe una caché por archivo o segmento, y un cambio en cualquier punto recalcula todo lo que viene después. Para aprovecharla al máximo, Claude Code ordena cada petición en **tres capas**, de la más estable a la más volátil:

| Capa | Contenido | Cambia cuando |
|---|---|---|
| System prompt | Instrucciones de base, definiciones de las herramientas | Cambia el conjunto de herramientas cargadas |
| Contexto de proyecto | `CLAUDE.md`, Auto Memory, reglas sin `paths:` | Al arrancar, después de `/clear` o `/compact` |
| Conversación | Mensajes, respuestas, tool results | En cada turno |

Un cambio en la conversación deja en la caché las dos capas superiores; un cambio en el system prompt lo invalida todo. El modelo y el effort no aparecen en la tabla pero cuentan: cada modelo tiene su propia caché, y en la mayoría de los modelos también cada nivel de effort, con la excepción, en octubre de 2026, de Opus 5.5, Sonnet 5.5 y Fable 5.1 con API key o suscripción. Para que un bloque entre en la caché debe además superar un **umbral mínimo de tokens**:

| Modelo | Mínimo de tokens |
|---|---|
| Fable 5.1, Fable 5, Opus 5.5, Opus 5, Sonnet 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1.024 tokens |
| Opus 4.7 | 2.048 tokens |
| Opus 4.6, Opus 4.5 | 4.096 tokens |
| Haiku 4.5 | 4.096 tokens |

El system prompt de Claude Code (~4.200 tokens) supera el umbral en todos los modelos y siempre es candidato a la caché. Desde la v2.1.154 Claude Code adopta por defecto un *system prompt* más ligero (*lean system prompt*) en todos los modelos salvo Haiku, Sonnet y los Opus hasta el 4.7 (en aquel momento, por tanto, solo Opus 4.8); hoy la exclusión afecta solo a Haiku 4.5, Sonnet 5, Opus 4.7 y los modelos anteriores, mientras que Sonnet 5.5, Opus 4.8 y posteriores y los Fable usan el prompt ligero, y la variable `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` o `0`) fuerza una de las dos opciones en cualquier modelo. El prompt ligero reduce todavía más el prefijo fijo, así que el valor indicado aquí hay que entenderlo como orden de magnitud.

**TTL de la caché.** La caché caduca tras un periodo de inactividad, y cada petición que la lee reinicia el temporizador. La API ofrece dos duraciones, 5 minutos y una hora, y la segunda cuesta más en escritura. En octubre de 2026 Claude Code pide la hora para la conversación principal solo con una suscripción Claude dentro del uso incluido en el plan; con API key, proveedor cloud o créditos de uso el valor predeterminado es 5 minutos, y lo es siempre para subagents, workflows y compactación. El TTL se elige con el ajuste `promptCacheTtl` (o `CLAUDE_CODE_PROMPT_CACHE_TTL`) para la conversación principal y con `subagentPromptCacheTtl` para el resto, ambos solo con los valores `5m` y `1h`.

**Qué invalida la caché.** El turno siguiente es más lento y más caro, y después el nuevo prefijo vuelve a la caché: ocurre cuando cambias de modelo (también con `opusplan`, que pasa de Opus a Sonnet en cada entrada o salida del Plan Mode), cuando cambias el effort en los modelos en los que cada nivel tiene su propia caché, cuando activas el fast mode, cuando conectas o quitas un servidor MCP con las herramientas cargadas de inmediato en lugar de diferidas, cuando habilitas un plugin que proporciona servidores MCP, cuando deniegas una herramienta entera con una regla de deny sin tool search, cuando compactas la conversación, cuando se acumulan muchas imágenes y después de una actualización de Claude Code.

**Qué no la invalida.** Modificar los archivos del repositorio, cambiar el permission mode o el output style, invocar skills y comandos, usar `/recap` y `/rewind` o lanzar un subagent no tocan el prefijo. Lo mismo vale para una modificación de `CLAUDE.md` durante la sesión, que sin embargo **no se aplica**: el archivo de la raíz y el de usuario se leen una vez al arrancar, y la nueva versión entra solo en el siguiente `/clear`, `/compact` o reinicio.

**Los archivos leídos.** El contenido leído con `Read` y los demás tool results entran en la capa de la conversación: desde el turno siguiente forman parte del prefijo y se releen desde la caché, pero la primera escritura se paga entera y se quedan en la ventana hasta que compactes. Por eso siguen siendo el coste vivo más difícil de amortizar.

#### Monitorizar con `/cost` y `/usage`

`/usage` (del que `/cost` y `/stats` son alias; `/stats` abre directamente la pestaña de estadísticas) muestra el consumo de la sesión actual, los límites del plan y las estadísticas de actividad. El bloque Session indica los tokens de la sesión por modelo, con una estimación en dólares calculada localmente a precio de lista: está pensado para quien usa la API, mientras que con una suscripción Pro o Max la cifra no tiene valor de facturación y lo que cuenta son las barras de uso del plan mostradas en la misma pantalla. Este es el ejemplo publicado en la [documentación sobre costes](https://code.claude.com/docs/en/costs):

```
Total cost:            $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

La línea `Prompt cache (main)` (desde la v2.1.251; aquí acortada) es la más útil para entender si la caché está funcionando: indica el número de peticiones, la cuota de tokens de entrada servidos desde la caché, los *misses* con la hora del último y los tokens reescritos, las reconstrucciones esperadas debidas a una compactación y el estado de la caché, caliente o fría, con el TTL en vigor. Desde la v2.1.260 indica también la causa probable del último miss, como un cambio en las definiciones de las herramientas. Afecta solo a la conversación principal, no a los subagents, y `/clear` la pone a cero junto con el resto del bloque. La lectura útil sigue siendo la relación entre lecturas y escrituras:

- **Cuota alta de tokens desde la caché, pocos misses** → perfecto: la «tara» fija se amortiza en muchos turnos.
- **Misses frecuentes** → el prefijo se invalida continuamente: busca un cambio de modelo o de effort, un servidor MCP que se conecta a mitad de sesión con las herramientas cargadas de inmediato, una compactación recién ocurrida.
- **Ningún dato de caché** → la línea termina con `no prompt caching reported by the API`: comprueba gateway y proveedor, que podrían eliminar los marcadores de caché.

Lánzalo cada 15-20 turnos en sesiones largas. Con una suscripción, la misma pantalla muestra también qué parte del consumo reciente se debe a skills, subagents, plugins y servidores MCP concretos, y señala los comportamientos, como el contexto largo o los misses de caché, que pesan al menos un 10%. Si ves un turno especialmente pesado, has encontrado dónde se ha leído algo muy voluminoso: un candidato para delegar en un subagent (ver [§8.6](#86-subagents-la-estrategia-estructural)).

#### Variables de entorno relevantes

```bash
# TTL de una hora para la conversación principal
# también con API key o proveedor cloud
# (las escrituras en caché cuestan más)
CLAUDE_CODE_PROMPT_CACHE_TTL=1h

# Presupuesto fijo de thinking: solo para los modelos
# de presupuesto fijo, como Opus 4.6 y Sonnet 4.6 sin
# razonamiento adaptativo
MAX_THINKING_TOKENS=8000
```

El flag `--exclude-dynamic-system-prompt-sections` sirve, en cambio, para las cargas automatizadas con varios usuarios:

```bash
# Con -p saca el contexto por usuario (por ejemplo la
# ruta de Auto Memory) fuera del system prompt:
# la caché pasa a ser reutilizable entre usuarios y máquinas
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` ya no es la palanca principal para contener los tokens de salida: Fable, Sonnet 5 y posteriores y Opus 4.7 y posteriores usan siempre el razonamiento adaptativo e ignoran los valores distintos de cero, y en Opus 5.5, Sonnet 5.5 y Fable ni siquiera `0` apaga el thinking. En estos modelos lo que se ajusta es el nivel de effort, que se regula con `/effort` o desde el selector de `/model`. Para depuración, `DISABLE_PROMPT_CACHING=1` desactiva la caché en todos los modelos.

> Para desactivar Auto Memory (otra partida que entra en el prefijo) ver [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory). Para monitorizar el peso de MCP y cómo desactivar servidores sin usar, ver [sección 11.7](11-mcp.md#117-gestionar-el-coste-de-los-servidores-mcp-en-el-contexto).

---

> ← [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) | [Índice](README.md) | [9. Seguridad, permisos y guardarraíles](09-seguridad.md) →
