# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) | [Índice](README.md) | [9. Seguridad, permisos y guardarraíles](09-seguridad.md) →

---

## 8. Gestión del contexto

La ventana de contexto es el recurso más valioso de Claude Code, y el que muchos gestionan peor. En este capítulo verás qué la llena, cómo empeora el trabajo del modelo cuando está demasiado llena y cómo intervenir antes.

### 8.1 Qué es el contexto y por qué importa

El **contexto** es todo lo que el modelo ve en un solo turno:

- el system prompt de Claude Code
- los archivos `CLAUDE.md` cargados
- el historial de la conversación
- la salida de las herramientas y el contenido de los archivos leídos
- las definiciones de las skills y de las herramientas MCP activas

Se mide en **tokens**. Con los modelos actuales, de Opus 4.7 en adelante, un millón de tokens contiene unas 555.000 palabras inglesas, o 2,5 millones de caracteres. Con los anteriores eran unas 750.000 palabras.

A 22 de diciembre de 2026, en Claude Code encuentras dos tamaños de ventana:

- **1.000.000 de tokens**: es la ventana nativa de Fable, Sonnet 5 y posteriores, Opus 4.7 y posteriores y Haiku 5.5. La usan sin sufijos ni configuraciones, también en Bedrock, Google Cloud y Foundry (véase 8.7).
- **200.000 tokens**: es la ventana de Haiku 4.5, y de Opus 4.6 y Sonnet 4.6 sin la variante `[1m]`. También se aplica donde la ventana está limitada, como en algunos gateways o con `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

No confundas la ventana del modelo con la **ventana de auto-compact**. Esta es el umbral a partir del cual Claude Code resume la conversación. En los modelos de 1M, por defecto es de 400.000 tokens (véase 8.5).

Una ventana grande no garantiza un rendimiento constante. Anthropic ha documentado el **context rot**: a medida que crecen los tokens, el modelo pierde precisión y encuentra peor la información. No es un bug, depende de la arquitectura de los transformers. Cada token está en relación con todos los demás, y las relaciones crecen de forma cuadrática. En la práctica, un modelo con el contexto al 90% no trabaja como uno fresco al 10%.

Así que no lo cargues todo para ver qué pasa. Elige qué entra, qué sale y cuándo volver a empezar de cero. Hoy esta disciplina se llama *context engineering*. La [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering) reconstruye su historia, la [sección 6.4.4](06-prompt-engineering.md#644-context-engineering-elegir-qué-entra-en-la-ventana) la aplica a la escritura de los prompts.

### 8.2 Qué pesa en el contexto

Antes incluso de tu primer prompt, una sesión ya ha cargado cierto número de tokens. Otras partidas se suman mientras trabajas.

**Siempre presentes, desde el arranque**

| Categoría | Peso orientativo |
|---------|----------|
| System prompt | ~4.200 tokens |
| Environment info (cwd, SO, shell, git status) | ~280 tokens |
| MCP tools (deferred) | ~120 tokens (solo nombres, esquemas bajo demanda) |
| `MEMORY.md`, el índice de la Auto Memory (si está activa) | hasta ~10.000 tokens (máx. 200 líneas / 25 KB) |
| `CLAUDE.md` jerárquicos, enteros | depende de la longitud |
| Skill descriptions (solo las skills que el modelo puede invocar) | presupuesto global igual al 1% de la ventana; máx. 1.536 caracteres por skill |

**Añadidas durante el trabajo**

| Categoría | Peso orientativo |
|---------|----------|
| Reglas con `paths:`, solo cuando Claude lee, escribe o modifica un archivo que coincide | depende de la longitud |
| Tool results (archivos leídos, salida de Bash, etc.) | muy variable, a menudo la partida más grande |
| Conversation (tus prompts + respuestas) | variable |

> Los valores son orientativos y vienen de la página [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentación. Cambian según la sesión, el modelo y la configuración. Para medir los tuyos usa `/context`.

Tres categorías merecen atención.

**1. Los `CLAUDE.md` se cargan enteros en cada sesión.** El prompt cache (véase 8.10) reduce su coste en los turnos siguientes, pero no el espacio que ocupan. Anthropic recomienda mantener cada archivo por debajo de las **200 líneas**: por encima, consumes tokens y el modelo sigue peor las instrucciones. Si el tuyo tiene 400, pasa una parte a skills, a la documentación del proyecto o a `CLAUDE.local.md`. Las instrucciones que afectan solo a una parte del código pueden convertirse en reglas en `.claude/rules/` con un frontmatter `paths:`. Se cargan solo cuando Claude trabaja en los archivos correspondientes (véase la [sección 7.5](07-memoria.md#75-claudemd-jerárquicos)).

**2. Las skills instaladas ocupan contexto aunque no las uses.** El contenido completo entra solo cuando se invoca una skill, pero la descripción está siempre: el modelo la necesita para decidir si la usa. La lista tiene un presupuesto igual al 1% de la ventana de contexto, y cada entrada se trunca a 1.536 caracteres. Si hay demasiadas skills, Claude Code quita las descripciones de las que menos invocas y deja solo el nombre. Así desaparecen las palabras clave que sirven para elegir la skill adecuada.

Con 50 skills instaladas «por si acaso» la ventana no se agota, pero la activación automática es menos fiable que con 10 bien elegidas. Instala solo las que usas. Para las demás tienes dos caminos:

- `disable-model-invocation: true` en el frontmatter, que quita del contexto también la descripción;
- la opción `skillOverrides`, que no toca el archivo. Con `"name-only"` queda solo el nombre. Con `"user-invocable-only"` la skill solo la invocas tú, con `/nombre`.

**3. Los tool results son la categoría que más crece.** Leer 30 archivos PHP para buscar un patrón puede costar más de 50.000 tokens. Un `npm run build` con mucha salida, todavía más. Aquí es donde los subagents (véase 8.6) ahorran más espacio.

### 8.3 Señales de contexto saturado

Cuando el contexto se acerca al límite, el comportamiento del modelo cambia:

- **Olvida cosas ya dichas.** Ignora una decisión de hace dos turnos o repite explicaciones ya dadas.
- **Responde más despacio.** Tiene más tokens que procesar.
- **Comete errores que antes no cometía.** Usa la convención equivocada, cita un archivo que no existe, propone código incoherente con el proyecto.

Si has configurado una status line con el indicador de contexto, también lo ves ahí. El campo `used_percentage` se refiere a la ventana de auto-compact. Para la ventana completa calcula `total_input_tokens * 100 / context_window_size`.

> **Qué no hacer.** La reacción instintiva es volver a explicarlo, o repetir el prompt con más detalles. Así añades más texto a un contexto que ya está lleno. En su lugar, lanza `/context`, mira qué pesa y usa `/compact` o `/clear`. Véanse 8.4 y 8.5.

### 8.4 El comando `/context`: leer y actuar

`/context` te dice cuánto contexto estás consumiendo, antes de que el problema se note en las respuestas. Muestra:

- el **porcentaje de contexto usado**, calculado sobre la ventana de auto-compact y no sobre la del modelo
- el **desglose por categoría**: system prompt, CLAUDE.md, skills, conversación, archivos leídos, salida de las herramientas

En el terminal ves una cuadrícula de colores, en la que cada celda es una porción de la ventana. La acompañan la leyenda, la lista de los archivos `CLAUDE.md` y de memoria cargados y algunas sugerencias: herramientas pesadas, memoria hinchada, capacidad restante. Si la conversación supera la ventana, un aviso indica por cuánto y qué comando libera espacio.

En modo fullscreen el detalle por partida aparece comprimido, y `/context all` lo expande. La línea de las skills indica el tamaño de la lista después del recorte del presupuesto, es decir, lo que el modelo recibe de verdad.

El ejemplo que sigue es un esquema simplificado, no la salida real. Se refiere a un modelo de 1M con la ventana de auto-compact por defecto de 400.000 tokens:

```
/context

Context usage: 21% (84.000 / 400.000 tokens)

  System prompt:           ~4.200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 niveles):   ~2.800 tokens
  Skills (8 activas):      ~3.100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18.000 tokens
  Tool results:           ~54.800 tokens
```

#### Lectura estratégica por categoría

Mira dónde está el peso, porque el remedio cambia:

- **Tool results por encima del 50% del total**: has leído muchos archivos o ejecutado comandos con mucha salida. Usa `/compact`, que conserva las decisiones y los archivos clave y descarta el resto.
- **Conversation hinchada**: has mezclado demasiadas tareas, o arrastras aclaraciones viejas. Si vas a cambiar de tarea, usa `/clear`.
- **System prompt, CLAUDE.md y skills altos**: es el peso fijo de la sesión, y ni `/compact` ni `/clear` lo reducen. Revisa cuántas skills tienes activas, cuánto miden los `CLAUDE.md` y cuánto ha crecido `MEMORY.md`.

#### Umbrales orientativos

Los modelos actuales tienen una ventana de 1 millón de tokens, pero rara vez conviene llenarla. La precisión baja con el número de tokens, y cada turno reenvía toda la conversación. Por eso piensa en tokens, no en porcentajes: `/context` muestra ambos.

| Tokens en uso | Qué hacer |
|------|-------------|
| Hasta 100.000 | Trabaja con normalidad |
| 100.000-200.000 | Cierra la tarea en curso y después `/compact` antes de abrir otra relacionada |
| Más de 200.000 | Intervén: `/compact` para conservar el hilo, `/clear` si cambias de tema |
| Unos 367.000 | Claude Code compacta por su cuenta, con la ventana por defecto |

Con la ventana por defecto de 400.000 tokens, 100.000 y 200.000 corresponden al 25% y al 50% de `/context`. Con `/autocompact 1M` pasan a ser el 10% y el 20%.

> **De dónde salen estos números.** Los 367.000 tokens vienen de la documentación. Los demás umbrales son del autor, de sesiones con código PHP y JS de tamaño medio: Anthropic no publica umbrales oficiales. Úsalos como punto de partida.

#### Elegir la ventana con `/autocompact`

`/autocompact` sin argumentos muestra el valor en uso. Con un valor entre 100K y 1M decides cuándo compacta Claude Code por su cuenta:

| Comando | Cuándo conviene |
|------|-------------|
| `/autocompact auto` | Es el valor por defecto, 400.000 tokens. Va bien para casi todos los proyectos |
| `/autocompact 200k` | Tareas breves y separadas, o consumo que conviene contener: las peticiones son más pequeñas |
| `/autocompact 1M` | Un único trabajo que debe mantener juntos muchos archivos (véase 8.7). Compacta en torno a los 967.000 tokens |
| `/autocompact 100k` | Haiku 5.5, que por encima de los 100.000 tokens de prompt cuesta cinco veces más |

Para decidir, hazte tres preguntas:

- **¿Hace falta todo el material a la vez?** Si es así, sube la ventana. Si necesitas las partes de una en una, deja `auto`.
- **¿Necesitas el contenido o solo la respuesta?** Si te basta con la conclusión de una búsqueda, encárgasela a un subagent (véase 8.6): los archivos leídos se quedan en su contexto.
- **¿Ha cambiado la tarea?** Entonces no necesitas más espacio, necesitas `/clear`.

La elección vale para el modelo en uso y queda guardada. Cuando termines el trabajo que pedía 1M, vuelve al valor por defecto con `/autocompact auto`.

#### Cuándo lanzar `/context`

- **Antes de una tarea pesada**, como un Plan Mode sobre un área grande o una auditoría de muchos archivos. Si ya partes de 200.000 tokens, mejor saberlo enseguida.
- **Cuando el modelo va lento o se equivoca.** Antes de concluir que «Claude hoy está tonto», comprueba el contexto.
- **Cada 30-40 minutos en las sesiones largas**, aunque no haya señales.

### 8.5 Compresión: `/compact` y `/clear`

- **`/compact`** resume la conversación y conserva las decisiones y el contexto clave. Sigues trabajando con el hilo de la conversación, pero con muchos menos tokens. Úsalo a mitad de sesión, cuando cierras una fase y abres otra relacionada.

  Puedes indicarle en qué concentrarse:

  ```
  /compact conservando las decisiones de arquitectura
           del refactor de auth y el patrón adoptado
           para el rate limiting
  ```

  Sin instrucciones, Claude decide qué es importante. Con Sonnet 5.6 pide también que conserve las rutas de los archivos, que puede perder en el resumen (véase el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos)).

- **`/clear`** abre una sesión nueva. Se mantienen `CLAUDE.md`, skills, system prompt y Auto Memory, que no forman parte de la conversación. Úsalo cuando cambias de tarea y no necesitas nada de la anterior. Los alias `/reset` y `/new` hacen lo mismo. Con `/clear nombre` le pones una etiqueta a la conversación anterior, que recuperas con `/resume`.

Un día típico:

```
[Inicio de la mañana]
> Refactor del módulo auth para usar JWT
[2 horas de trabajo, /context dice 230.000 tokens]

/compact conservando la decisión de JWT con refresh token rotation

[Apertura de una nueva fase]
> Ahora añade los tests unitarios del nuevo módulo auth

[Tarde, tarea completamente distinta]
/clear

> Actualiza la documentación de la API para reflejar el cambio de endpoint
```

#### Auto-compact: cuando la compactación arranca sola

Si no intervienes, Claude Code compacta por su cuenta cerca del umbral, con el mismo mecanismo de `/compact`. Así que una ventana llena no cierra la sesión. El momento depende del modelo:

- **Modelos con 1M nativo**: el valor por defecto, `auto`, es de 400.000 tokens y la compactación se dispara en torno a los 367.000. Lo indica la [configuración de los modelos](https://code.claude.com/docs/en/model-config).
- **Opus 4.6 y Sonnet 4.6 sin `[1m]`**: compactan en el límite de los 200.000.

El valor de 400.000 llegó con la v2.1.334, en despliegue gradual. Antes se disparaba en torno a los 967.000 tokens. La excepción es una conversación que ya supera los 400.000 tokens: si la retomas, usa toda la ventana de 1M hasta la primera compactación.

La compactación automática llega a menudo a mitad de una tarea y decide por su cuenta qué conservar. Anticípate con un `/compact` dirigido al final de cada fase.

Puedes mover el umbral de tres maneras:

- **`/autocompact`** con un valor, como has visto en la sección 8.4. Vale desde ese momento y para las sesiones siguientes con el mismo modelo.
- **`--autocompact`** al arrancar, para una sola sesión, sin modificar la configuración guardada.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, pensada para scripts y entornos en la nube. Acepta un número de tokens como `500000`, también en la forma `500k`, y prevalece sobre el comando, el flag y la configuración.

Claude Code guarda la elección en la configuración de usuario, en `modelSettings`, separada por modelo. Por tanto, si pasas de Opus 5.5 a Opus 5.6 tienes que volver a fijarla. También la encuentras en `/config`, en la línea «Auto-compact window». Para un umbral único en todos los modelos, escribe la clave `autoCompactWindow` en el archivo de configuración.

Otras tres variables regulan la compactación:

- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` indica a qué porcentaje de la ventana de auto-compact compactar. Con la misma ventana solo puede adelantar el momento. Pero atención: en los modelos con 1M nativo devuelve a 1M también la ventana por defecto. Con 50 compactas a unos 500.000 tokens, no a 200.000.
- `DISABLE_AUTO_COMPACT=1` apaga la compactación automática, incluida la que se hace en reposo, y deja `/compact`.
- `DISABLE_COMPACT=1` las apaga todas.

La **compactación en reposo** (*idle compaction*) está activa por defecto. Si dejas parada durante casi una hora una conversación de más de 200.000 tokens, Claude Code la resume antes de que caduque la caché. Al volver encuentras un resumen en lugar de la conversación. Solo ocurre con la caché de una hora, es decir, normalmente con una suscripción dentro del uso incluido (véase 8.10). Para apagarla usa la línea «Idle compaction» de `/config` o `"idleCompaction": false` en la configuración.

#### Qué sobrevive a la compactación

La compactación sustituye el historial por un resumen, pero no todo acaba resumido. Las dos tablas sintetizan la página [Explore the context window](https://code.claude.com/docs/en/context-window) en diciembre de 2026.

**Se mantiene o vuelve por sí solo**

| Elemento | Después de la compactación |
|--------|---------|
| System prompt y output style | Se mantienen invariables |
| `CLAUDE.md` de la raíz y reglas sin `paths:` | Se recargan desde el disco |
| Auto Memory | Se recarga desde el disco |
| Plan escrito en Plan Mode | Se recarga desde el disco |
| Lista de las descripciones de las skills | Se recarga |

**Se reduce o vuelve en parte**

| Elemento | Después de la compactación |
|--------|---------|
| Reglas con `paths:` y `CLAUDE.md` de las subcarpetas | Resumidos; vuelven cuando Claude relee un archivo que coincide |
| Archivos leídos o modificados | Quedan las rutas de cinco archivos como máximo, los más recientes entre los modificados; Claude los relee si hacen falta |
| Skills invocadas | Se reinyectan, hasta 5.000 tokens por skill y 25.000 en total |
| Contexto añadido por los hooks | Resumido con el resto |

Si una regla debe resistir la compactación, pásala al `CLAUDE.md` de la raíz o quítale el frontmatter `paths:`. En una skill larga pon al principio las instrucciones más importantes, porque el truncado conserva la parte inicial del archivo. Para un control más fino está el hook `SessionStart` con matcher `compact`, que reinyecta contexto después de cada compactación (véase el [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)).

#### Compactar solo una parte y retomar el hilo

Para resumir solo una parte de la conversación usa `/rewind`. Selecciona un mensaje y elige **Summarize from here** para la parte posterior, o **Summarize up to here** para la anterior. El resto queda intacto.

`/recap` genera un resumen de la sesión de 400 caracteres como máximo, para leerlo en el terminal. No sustituye el historial, así que no libera contexto. Sirve para retomar el hilo después de una pausa. Claude Code también lo muestra por su cuenta, cuando vuelves al terminal pasados unos minutos.

Si el trabajo debe pasar a otra carpeta, a otra herramienta o a un compañero, está la skill `handoff` de Matt Pocock. Resume la conversación en un documento, guardado en la carpeta temporal del sistema, desde el que otro agente puede continuar. La encuentras en la [sección 10.3.6](10-skills.md#1036-mattpocockskills).

### 8.6 Subagents: la estrategia estructural

`/compact` y `/clear` se usan cuando el contexto ya está lleno. Los subagents evitan que se llene. Según la documentación de Anthropic, permiten *«preservar el contexto manteniendo la exploración y la implementación fuera de la conversación principal»*. El [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado) los explica en detalle. En resumen:

1. El agente principal delega una tarea en un subagent, integrado como `Explore` o personalizado.
2. El subagent trabaja en una **ventana separada**, con herramientas e instrucciones propias.
3. Al final devuelve solo un resumen: ni los 30 archivos leídos ni los 80 KB de salida de la build.

Conviene sobre todo en tres casos:

- **Búsqueda de patrones en muchos archivos.** Piensa en la petición *«Encuentra todas las funciones PHP que no tienen nonce verification en el plugin»*. El agente principal leería ~50 archivos y los tendría en el contexto. Con un subagent recibes un resumen de 7 funciones vulnerables, con archivo y línea.
- **Auditorías masivas.** Para la code review de un plugin, tres subagents en paralelo (seguridad, rendimiento, estilo) producen tres resúmenes. El agente principal los reúne sin ver los archivos uno por uno.
- **Exploración de un área desconocida.** Antes de un refactor pide a `Explore` *«entiende cómo está estructurado el módulo de notificaciones»*. Recibes un resumen de unos 1.500 tokens en lugar de 60.000 tokens de código.

Si te das cuenta de que has leído 30 archivos para producir 200 tokens de salida, era un trabajo para un subagent.

### 8.7 Modelos con ventana de 1M tokens: cuándo pasarse

En los modelos actuales la ventana de 1M ya está ahí, en la API y en Claude Code. El sufijo `[1m]` solo hace falta para Opus 4.6 y Sonnet 4.6. Pero Claude Code compacta en torno a los 367.000 tokens: para usar toda la ventana hace falta `/autocompact 1M`.

En la API, desde la generación 4.6 en adelante, el precio por token es idéntico entre 200K y 1M. La única excepción es Haiku 5.5, que por encima de 100K tokens de prompt quintuplica las tarifas. Aun así pagas todos los tokens que usas, y un contexto grande tiene un coste en atención del modelo (véase el context rot en la [sección 8.1](#81-qué-es-el-contexto-y-por-qué-importa)).

#### Modelos con 1M nativo (diciembre de 2026)

| Modelo | Ventana en Claude Code | Notas |
|---|---|---|
| Fable 5.2, Fable 5.1, Fable 5 | 1M nativo | `fable` apunta a Fable 5.2 |
| Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | 1M nativo | `opus` apunta a Opus 5.6 |
| Sonnet 5.6, Sonnet 5.5, Sonnet 5 | 1M nativo | `sonnet` apunta a Sonnet 5.6 |
| Haiku 5.5 | 1M nativo | `haiku` apunta a Haiku 5.5; por encima de 100K tokens de prompt cuesta más |
| Opus 4.6, Sonnet 4.6 | 200K, 1M con `[1m]` | En algunos planes requiere créditos de uso |
| Haiku 4.5 | 200K | Sin variante de 1M |

#### Sintaxis de activación para los modelos que la requieren

Para Opus 4.6 y Sonnet 4.6 añade el sufijo al nombre del modelo:

```bash
# Durante una sesión
/model claude-opus-4-6[1m]

# Al arrancar desde el terminal
claude --model "claude-sonnet-4-6[1m]"

# Variable de entorno (por defecto en cada sesión nueva)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **Estado actual (verificado el 22 de diciembre de 2026 en la [documentación oficial](https://platform.claude.com/docs/en/build-with-claude/context-windows) y en la [configuración de los modelos de Claude Code](https://code.claude.com/docs/en/model-config)).** Con `[1m]`, Opus 4.6 está incluido en los planes Max, Ultra, Team y Enterprise y requiere créditos de uso en Pro. Sonnet 4.6 los requiere en todos los planes de suscripción. En la API de pago por uso los dos son accesibles.
>
> Detrás de un gateway LLM, la ventana efectiva depende de cómo esté configurado. Si el gateway se queda en 200K, configura `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`: así Claude Code compacta antes de superar el límite. Para el estado actualizado está la [tabla oficial de modelos](https://platform.claude.com/docs/en/models/overview).

#### Cuándo tiene sentido usar toda la ventana de 1M

Hoy la elección está entre los 400.000 tokens por defecto y `/autocompact 1M`. Conviene subir el umbral en casos como estos:

- **Auditoría de un plugin con más de 80 archivos PHP**, cuando tienes que razonar sobre patrones cruzados. Un ejemplo: todos los puntos en los que se accede a la base de datos, en una sola pasada.
- **Comparación entre dos ramas grandes** antes de un merge complejo.
- **Migración entre módulos**, cuando las decisiones en un área dependen de cómo trabajan otras 5-6.
- **Documentación legacy extensa**, que hay que tener completa en el contexto para escribir una guía nueva coherente con todo.

#### Cuándo NO hace falta

- **Tareas en pocos archivos** (3-10): los 400.000 tokens por defecto bastan y sobran.
- **Debugging puntual** o corrección de un bug aislado.
- **Refactor incremental**, una función cada vez.
- **Sesiones exploratorias** en las que cambias a menudo de dirección: mejor un `/clear` de vez en cuando.

### 8.8 Regla práctica y mentalidad

> Si te das cuenta de que has hecho tres cosas distintas en la misma sesión, probablemente deberías haber usado `/clear` dos veces.

Las sesiones enfocadas dan mejores resultados y consumen menos tokens. El contexto es **un recurso escaso, no un cubo de basura**.

#### Herramientas de gestión del contexto: dónde están en la guía

- Modelo adecuado para la tarea: [sección 5.5](05-plan-mode.md#55-opusplan-el-modelo-adecuado-para-cada-cosa) (`opusplan`, elección del modelo)
- `CLAUDE.md` por debajo de las 200 líneas y `MEMORY.md` como índice, con los topic files bajo demanda: [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory)
- Solo las skills que hacen falta: [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)
- Subagents: [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)
- Hooks para filtrar la salida de las herramientas: [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)

### 8.9 La arquitectura adecuada: guía para elegir

Claude Code se amplía con cinco mecanismos: `CLAUDE.md`, Auto Memory, skills, subagents y hooks. Los casos de uso se solapan. ¿Una convención de código va en `CLAUDE.md` o en una skill? ¿Una automatización va en un hook o en un custom slash command? ¿Un área desconocida la explora el agente principal o un subagent?

#### 8.9.1 CLAUDE.md

- **Caso de uso**: convenciones, stack, reglas inquebrantables que valen para cada sesión de un proyecto (lenguaje, framework, estructura de carpetas, comandos de build, antipatrones que evitar).
- **Coste de contexto**: alto, se carga entero en cada sesión. Mantén el archivo < 200 líneas.
- **Cuándo usarlo**: tienes reglas estables que el modelo debe conocer siempre antes de empezar a trabajar.
- **Límite**: el archivo de proyecto no cubre las preferencias comunes a varios proyectos (para esas, `~/.claude/CLAUDE.md` y `~/.claude/rules/`) ni los aprendizajes dinámicos (para esos, la Auto Memory).

`CLAUDE.md` es lo primero que Claude lee cuando abres una sesión en un proyecto. Cada línea es una regla que respetar en cualquier tarea.

Para decidir, hazte una pregunta: ¿esta regla debe valer también la próxima vez que abra Claude Code aquí? Si es así, va en `CLAUDE.md`. Si solo vale para la sesión o para una tarea concreta, escríbela en el chat.

El archivo contiene reglas operativas escuetas, no documentación discursiva ni tutoriales. Es estático: no se adapta a lo que Claude aprende con el tiempo.

#### 8.9.2 Auto Memory

- **Caso de uso**: aprendizajes que pasan de una sesión a otra en el mismo repositorio: comandos de build, correcciones que recordar, decisiones que Claude no puede deducir del código.
- **Coste de contexto**: bajo, porque solo se carga `MEMORY.md` (índice, máx. ~10.000 tokens); los topic files van bajo demanda.
- **Cuándo usarla**: quieres que Claude aprenda con el tiempo de cómo trabajas, sin repetir las mismas instrucciones en cada sesión nueva.
- **Límite**: no es un repositorio de documentación: solo reglas y preferencias concisas. Si el índice `MEMORY.md` pasa de las 200 líneas, hay que podarlo.

Claude escribe por su cuenta en la Auto Memory cuando aprende algo que recordar: una manera tuya de trabajar, una preferencia de estilo, una corrección repetida. El índice `MEMORY.md` se carga siempre, los topic files solo cuando hacen falta (véase la [sección 7.10](07-memoria.md#710-anatomía-de-la-carpeta-memory)).

Si corriges a Claude sobre lo mismo por segunda vez, esa corrección hay que memorizarla. La memoria queda ligada al proyecto y a la máquina local (véase la [sección 7.9](07-memoria.md#79-dónde-viven-las-memorias)). Las preferencias válidas en todos los proyectos van en `~/.claude/CLAUDE.md` o en `~/.claude/rules/`.

Al arrancar, Claude Code lee solo las primeras 200 líneas (o 25 KB) del índice. Lo que supera el umbral no se lee, así que elimina periódicamente las entradas obsoletas.

#### 8.9.3 Skills

- **Caso de uso**: playbook codificado y reutilizable (procedimiento, marco de análisis, patrón de escritura) que puedes invocar desde cualquier sesión.
- **Coste de contexto**: bajo, la descripción (máx. 1.536 caracteres) entra en una lista con un presupuesto global del 1% de la ventana; el contenido completo, solo si se invoca.
- **Cuándo usarla**: un procedimiento recurrente que quieres estandarizar o distribuir (`/security-review`, `/simplify`, skills de empresa).
- **Límite**: con muchas skills el presupuesto se agota y las descripciones menos usadas se eliminan: mejor 10 skills certeras que 50 «por si acaso».

Una skill es un archivo Markdown que entra en el contexto cuando la invocas con `/nombre-skill` o cuando Claude la elige. Contiene instrucciones, listas de comprobación y referencias a patrones o frameworks. También puede orquestar subagents, usar herramientas y producir salidas estructuradas.

Escríbela para un procedimiento que repites a menudo, o que quieres compartir con el equipo. Los casos típicos son la revisión de seguridad, el análisis de rendimiento y la refactorización según un estilo acordado. La escribes una vez y obtienes el mismo procedimiento en cada invocación.

El riesgo, con demasiadas skills, es perder las descripciones de las que menos invocas (véase la [sección 8.2](#82-qué-pesa-en-el-contexto)). Regla práctica: instala solo las skills que uses al menos una vez a la semana.

#### 8.9.4 Subagents

- **Caso de uso**: tareas con mucha lectura que hincharían el contexto principal: auditorías, exploración del código, búsqueda de patrones en muchos archivos, análisis comparativos.
- **Coste de contexto**: casi cero en el principal, porque trabaja en una ventana separada y devuelve solo el resumen.
- **Cuándo usarlo**: estás a punto de leer más de 20 archivos para producir una salida sintética, o quieres paralelizar 3 auditorías independientes.
- **Límite**: mayor latencia (es otra llamada), ningún estado compartido entre el subagent y el principal (salvo los forks, que heredan la conversación), el resumen puede perder detalles.

El subagent es una instancia separada de Claude. Recibe una tarea precisa, lee los archivos, elabora el análisis y devuelve solo el resultado. Los archivos que ha leído no entran en el contexto principal.

Úsalo cuando estés a punto de leer más de 20 archivos para una salida de pocas líneas. Funciona bien en paralelo. Tres subagents en tres áreas del código terminan antes que un solo agente principal que las explora en secuencia, y el contexto principal se mantiene ligero.

El subagent no ve los análisis ni los razonamientos que ya ha hecho el agente principal. La excepción son los forks, que heredan la conversación (véase el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)). Si una decisión requiere los detalles de los archivos originales, no delegues.

#### 8.9.5 Hooks

- **Caso de uso**: automatización determinista sobre eventos del ciclo de vida (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.): formateo, validación, logs, bloqueos de seguridad.
- **Coste de contexto**: cero o negativo, porque a menudo un hook *reduce* el contexto al filtrar la salida ruidosa antes de que llegue al modelo.
- **Cuándo usarlo**: quieres que algo ocurra siempre en respuesta a un evento, con independencia de lo que decida el modelo.
- **Límite**: es determinista, no semántico: no «entiende», ejecuta. No sustituye a subagents ni a skills cuando hace falta el criterio del modelo.

Un hook es un comando de shell, o un script, que se ejecuta automáticamente ante un evento de Claude Code. Por ejemplo, antes o después de usar una herramienta, al enviar un mensaje, al final de la sesión. Si usar una skill o un subagent lo decide Claude, el hook en cambio se dispara siempre.

Úsalo cuando algo debe ocurrir siempre, o nunca. Algunos ejemplos: `prettier` después de cada `Edit`, una comprobación de lint antes de cada `Bash`, el bloqueo de los comandos peligrosos.

El hook no sabe por qué Claude está usando esa herramienta. Para una regla como «formatea solo si es un archivo de producción» hace falta el criterio de Claude, es decir, una skill o una instrucción en `CLAUDE.md`.

**Cómo elegir.** Parte del síntoma:

- Corriges a Claude sobre lo mismo por segunda vez: pon la regla en `CLAUDE.md` o en la Auto Memory. En `CLAUDE.md` va solo lo que vale para cada sesión del proyecto.
- Lees decenas de archivos para producir un resumen: usa un subagent.
- Repites el mismo procedimiento por tercera vez: escribe una skill. A su vez puede delegar: `/security-review`, por ejemplo, encarga la lectura masiva a un subagent `Explore` y después redacta el informe.
- Quieres que algo ocurra en cualquier caso: usa un hook. Se suma a los otros cuatro, no los sustituye.

### 8.10 Prompt cache y observabilidad del consumo

En cada turno Claude Code reenvía el contexto entero. Para no pagarlo completo cada vez, aplica automáticamente el prompt cache de Anthropic.

#### Cómo funciona el prompt cache

El **prompt cache** memoriza el prefijo de una petición, es decir, su parte inicial. En la petición siguiente, la parte que no ha cambiado se relee desde la caché, y solo la nueva se procesa desde cero.

La lectura cuesta normalmente el **10% del precio normal de los tokens de entrada**, con un ahorro del 90%. En los modelos más recientes cuesta todavía menos: 5% en Opus 5.6, Opus 5.5, Sonnet 5.6 y Sonnet 5.5, 2,5% en Fable 5.2 y Fable 5.1. También las respuestas llegan antes. En una sesión larga, con muchos servidores MCP activos, la diferencia se nota.

La correspondencia es exacta: un cambio en cualquier punto recalcula todo lo que viene después. No existe una caché por archivo. Por eso Claude Code ordena cada petición en **tres capas**, de la más estable a la más variable:

| Capa | Contenido | Cambia cuando |
|---|---|---|
| System prompt | Instrucciones de base, definiciones de las herramientas | Cambia el conjunto de herramientas cargadas |
| Contexto de proyecto | `CLAUDE.md`, Auto Memory, reglas sin `paths:` | Al arrancar, después de `/clear` o `/compact` |
| Conversación | Mensajes, respuestas, tool results | En cada turno |

Un cambio en la conversación deja en la caché las dos capas superiores. Uno en el system prompt lo invalida todo. También cuentan el modelo y el effort. Cada modelo tiene su propia caché, y en la mayoría de los modelos también la tiene cada nivel de effort. Las excepciones, en diciembre de 2026, son Opus 5.5 y posteriores, Sonnet 5.5 y posteriores, Fable 5.1 y posteriores y Haiku 5.5.

Para entrar en la caché, un bloque debe superar un umbral mínimo de tokens:

| Modelo | Mínimo de tokens |
|---|---|
| Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1.024 tokens |
| Opus 4.7 | 2.048 tokens |
| Opus 4.6, Opus 4.5 | 4.096 tokens |
| Haiku 4.5 | 4.096 tokens |

El system prompt de Claude Code (~4.200 tokens) supera el umbral en todos los modelos. El valor es un orden de magnitud, porque los modelos más recientes usan una versión más corta. La completa se mantiene en Haiku 4.5, Sonnet 5, Opus 4.7 y modelos anteriores. Con `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` o `0`) eliges tú cuál usar.

**TTL de la caché.** La caché caduca tras un periodo de inactividad, y cada petición que la lee pone el temporizador a cero. La API tiene dos duraciones, 5 minutos y una hora. La segunda cuesta más en escritura.

En diciembre de 2026 Claude Code pide la caché de una hora solo para la conversación principal, con una suscripción a Claude dentro del uso incluido en el plan. Con API key, proveedor cloud o créditos de uso, el valor por defecto es 5 minutos. Normalmente lo es también para subagents, workflows y compactación. Puedes elegirlo tú, con los valores `5m` y `1h`:

- para la conversación principal, la opción `promptCacheTtl` o la variable `CLAUDE_CODE_PROMPT_CACHE_TTL`;
- para el resto, la opción `subagentPromptCacheTtl`.

**Qué invalida la caché.** Después de una de estas acciones el turno siguiente es más lento y caro, y luego el nuevo prefijo vuelve a la caché:

- cambias de modelo, también con `opusplan`, que pasa de Opus a Sonnet en cada entrada o salida del Plan Mode
- cambias el effort en los modelos en los que cada nivel tiene su propia caché
- activas el fast mode
- conectas o quitas un servidor MCP con las herramientas cargadas de inmediato en lugar de diferidas, o habilitas un plugin que proporciona uno
- deniegas una herramienta entera con una regla de deny, sin tool search
- compactas la conversación
- acumulas muchas imágenes
- actualizas Claude Code

**Qué no la invalida.** Puedes modificar los archivos del repositorio, cambiar el modo de permiso o el output style, invocar skills y comandos, usar `/recap` y `/rewind` o lanzar un subagent. También una modificación de `CLAUDE.md` durante la sesión deja intacta la caché, pero **no se aplica enseguida**. Claude Code lee el archivo de la raíz y el de usuario al arrancar. La nueva versión entra en el siguiente `/clear`, `/compact` o reinicio.

**Los archivos leídos.** El contenido leído con `Read` y los demás tool results entran en la capa de la conversación. Desde el turno siguiente se releen desde la caché, pero la primera escritura se paga entera. Se quedan en la ventana hasta que compactas.

#### Monitorizar con `/cost` y `/usage`

`/usage` muestra el consumo de la sesión, los límites del plan y las estadísticas de actividad. `/cost` y `/stats` son alias, y `/stats` abre directamente la pestaña de estadísticas.

El bloque Session indica los tokens por modelo y una estimación en dólares, calculada en local a precio de lista. Sirve a quien usa la API. Con una suscripción Pro, Max o Ultra la cifra no es lo que pagas: mira las barras de uso del plan en la misma pantalla. Este es el ejemplo de la [documentación sobre costes](https://code.claude.com/docs/en/costs):

```
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
```

Después de la primera respuesta de la API, el bloque tiene una línea más, `Prompt cache (main)`. La documentación la muestra en un ejemplo aparte, con números independientes de los de arriba:

```
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

La línea, aquí acortada, dice si la caché está funcionando. Indica:

- el número de peticiones y la cuota de tokens de entrada servidos desde la caché
- los *misses*, con la hora del último, los tokens reescritos y la causa probable, como un cambio en las definiciones de las herramientas
- las reconstrucciones esperadas después de una compactación
- el estado de la caché, caliente o fría, con el TTL en vigor

Se refiere solo a la conversación principal, no a los subagents, y `/clear` la pone a cero con el resto del bloque. Léela así:

- **Cuota alta desde la caché, pocos misses**: todo va bien, el peso fijo se amortiza en muchos turnos.
- **Misses frecuentes**: el prefijo cambia continuamente. Busca un cambio de modelo o de effort, un servidor MCP conectado a mitad de sesión con las herramientas cargadas de inmediato, una compactación recién hecha.
- **Ningún dato de caché**: la línea termina con `no prompt caching reported by the API`. Revisa el gateway y el proveedor, que podrían estar eliminando los marcadores de caché.

En las sesiones largas lanza `/usage` cada 15-20 turnos. Con una suscripción ves también cuánto pesan las skills, los subagents, los plugins y cada servidor MCP. La pantalla señala los comportamientos que suponen al menos el 10%, como el contexto largo o los misses de caché. Si un turno es muy pesado, ahí Claude ha leído algo voluminoso: la próxima vez delégalo en un subagent (véase la [sección 8.6](#86-subagents-la-estrategia-estructural)).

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
# ruta de la Auto Memory) fuera del system prompt:
# la caché se puede reutilizar entre usuarios y máquinas
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` ya cuenta poco. Fable, Sonnet 5 y posteriores, Haiku 5.5 y Opus 4.7 y posteriores usan siempre el razonamiento adaptativo e ignoran los valores distintos de cero. En Opus 5.5 y posteriores, Sonnet 5.5 y posteriores, Haiku 5.5 y Fable ni siquiera `0` apaga el thinking. Para contener los tokens de salida regula el effort, con `/effort` o desde el selector de `/model`.

Para el debugging, `DISABLE_PROMPT_CACHING=1` desactiva la caché en todos los modelos.

> Para desactivar la Auto Memory, otra partida que entra en el prefijo, véase el [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory). Para medir el peso de los servidores MCP y desactivar los que no usas, véase la [sección 11.7](11-mcp.md#117-gestionar-el-coste-de-los-servidores-mcp-en-el-contexto).

---

> ← [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) | [Índice](README.md) | [9. Seguridad, permisos y guardarraíles](09-seguridad.md) →
