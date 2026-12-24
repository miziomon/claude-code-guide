# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Comandos y atajos esenciales](04-comandos.md) | [Índice](README.md) | [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) →

---

## 5. Plan Mode: pensar antes de escribir

En **Plan Mode** Claude lee el proyecto, puede lanzar comandos de shell de exploración y propone un plan. Las modificaciones de archivos quedan bloqueadas hasta que lo apruebas. Es probablemente la primera función que hay que aprender para usar Claude Code con seguridad.

### 5.1 Por qué es importante

Sin Plan Mode, Claude ejecuta enseguida: pides una «pequeña corrección» y te encuentras con 12 archivos modificados en 15 segundos. Con Plan Mode primero se razona sobre el plan y después se toca el código.

### 5.2 Cómo activarlo

Tienes tres formas de entrar:

- **`/plan`** funciona desde cualquier modo de permiso. Puedes añadir directamente la tarea: `/plan corrige el bug de autenticación`.
- **`Shift+Tab`** pasa al modo de permiso siguiente. Púlsalo hasta que en la barra del prompt leas `⏸ plan mode on`.
- **`claude --permission-mode plan`** inicia la sesión ya en planificación.

El ciclo de `Shift+Tab` es `default → acceptEdits → plan`, y después `bypassPermissions` y `auto` cuando están disponibles (véase la [sección 4.7](04-comandos.md#47-atajos-de-teclado)). Desde `default` hacen falta, por tanto, dos pulsaciones. Desde `auto`, que a partir de la v2.1.284 es el modo de partida en todos los planes, hacen falta tres, porque la primera devuelve a `default`.

> **Comprueba siempre el indicador**: si la sesión se ha iniciado en modo de pantalla completa, con un terminal de al menos 110 columnas de ancho, `/plan` puede abrir el plan en una barra lateral. En ese caso sigues en el modo de permiso en el que estabas, `Shift+Tab` se salta `plan` y las modificaciones **no** están bloqueadas. Si no lees `plan mode on`, sal y reinicia con `claude --permission-mode plan`.

Para que todas las sesiones de terminal de un proyecto arranquen en Plan Mode, configura `"defaultMode": "plan"` dentro de `permissions` en `.claude/settings.json`.

> **Nota para Windows**: si `Shift+Tab` no cambia de modo, usa `Alt+M` o el comando `/plan`. Ocurre cuando el runtime no habilita el modo de entrada VT.

### 5.3 Herramientas disponibles en Plan Mode

Claude usa las herramientas de lectura y búsqueda:

- `Read` para leer los archivos
- `Glob` y `Grep` para buscar, pero solo en Windows: desde la v2.1.117, en macOS, Linux y WSL Claude busca con `find` y `grep` a través de `Bash`
- `WebFetch` y `WebSearch` para la búsqueda en línea
- `Agent` (la herramienta que antes se llamaba `Task`) para delegar búsquedas en subagents, cuando Claude lo considera útil

También **`Bash` está permitido**, para los comandos de exploración. Quién los controla depende de la sesión:

- Si el auto mode está disponible, los examina su classifier en tu lugar: los aprobados se ejecutan, los rechazados se bloquean. Es el comportamiento por defecto, regulado por la opción `useAutoModeDuringPlan`.
- Si el auto mode no está disponible, o has puesto `useAutoModeDuringPlan` a `false`, Claude Code pide tu aprobación. La excepción son los comandos que reconoce como de solo lectura.

Las **modificaciones de archivos** (`Edit`, `Write`, `NotebookEdit`) quedan bloqueadas hasta la aprobación del plan. El bloqueo afecta solo a estas herramientas: un comando de shell que se ejecuta durante la planificación puede, aun así, cambiar algún archivo.

Hay un caso en el que el bloqueo no se aplica: las sesiones interactivas de terminal iniciadas con el modo `bypassPermissions` disponible en el ciclo. Claude sigue recibiendo la instrucción de no modificar nada, pero Claude Code no la hace cumplir.

### 5.4 Ejemplo de workflow con Plan Mode

```
[/plan, o Shift+Tab hasta "plan mode on"]

Prompt: "Tengo que migrar el sistema de logging de error_log() a Monolog.
Analiza todas las ocurrencias y propón un plan de migración incremental."

Claude responde con:
- Lista de los 23 archivos implicados
- Estrategia de migración en 4 fases
- Riesgos y puntos de atención
- Estimación de complejidad para cada fase

[Revisas el plan]
[Si está bien: eliges una opción "Yes" en el menú de aprobación]
[Claude ejecuta el plan]
```

Para encontrar las ocurrencias de `error_log()` Claude lanza `grep` a través de `Bash`. Si el auto mode está disponible, el classifier aprueba por sí solo los comandos de solo lectura y no te pregunta nada.

#### Aprobar (o rechazar) el plan

Cuando el plan está listo, Claude lo presenta y pregunta cómo proceder con un menú de tres opciones:

- **Yes, and use auto mode**: aprueba y continúa en auto mode. Si el auto mode no está disponible, la opción pasa a ser **Yes, auto-accept edits**. Si has iniciado la sesión con el modo `bypassPermissions` disponible, propone pasar a ese.
- **Yes, manually approve edits**: aprueba, pero tendrás que confirmar cada modificación una por una.
- **No, keep planning**: sigues en Plan Mode y le dices a Claude qué cambiar.

Antes de elegir puedes pulsar `Ctrl+G` para abrir el plan en tu editor de texto y corregirlo.

> **Cuidado con `Shift+Tab`**: ante este menú **aprueba el plan**. Para salir sin aprobar, pulsa antes `Esc` y después `Shift+Tab`. En cambio, cuando el menú no está abierto, `Shift+Tab` sale de Plan Mode y pasa al modo siguiente del ciclo.

Si la exploración ha llenado la ventana de contexto, resulta útil la opción `showClearContextOnPlanAccept`. Añade al principio del menú una cuarta opción, que aprueba el plan y a la vez vacía el contexto acumulado durante la planificación.

Después de la aprobación, para volver a planificar entra de nuevo con `Shift+Tab` o antepón `/plan` al prompt siguiente.

### 5.5 opusplan: el modelo adecuado para cada cosa

Para analizar un problema complejo hace falta un modelo que razone bien. Ejecutar un plan ya aprobado suele ser un trabajo más mecánico: ediciones repetitivas, código de un patrón ya definido, comandos que lanzar.

**`opusplan`** es un alias de modelo que sigue esta división: usa **Opus durante Plan Mode** y pasa por sí solo a Sonnet cuando apruebas el plan. Lo activas así:

```bash
# Durante una sesión
/model opusplan

# Al arrancar
claude --model opusplan

# En settings.json (persistente)
{ "model": "opusplan" }
```

>
> **`opusplan` y la ventana de 1M.** En Plan Mode `opusplan` usa la **misma ventana de contexto que el alias `opus`**. Su tamaño depende de los modelos a los que apuntan los alias:
>
> - Con los modelos actuales de la API de Anthropic (Opus 5.6 en planificación, Sonnet 5.6 en ejecución, véase la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude)) ambas fases tienen la ventana de 1M, en todos los planes y sin configuración.
> - Si has fijado los alias en Opus 4.6 y Sonnet 4.6, la ventana se queda en 200K. Para tener 1M en ambas fases usa el alias **`opusplan[1m]`**, que también se puede elegir desde `/model` a partir de la v2.1.265 ([fuente oficial](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Como alternativa, `claude --model opus` (o `/model opus` en la sesión) lo pone todo en Opus. Pagas Opus también en la ejecución, así que resérvalo para los casos que lo justifican, como una auditoría que abarca varios módulos o un refactor que atraviesa decenas de archivos.
>

#### Por qué tiene sentido (economía de tokens)

En diciembre de 2026, en la API de Anthropic, Opus 5.6 cuesta 4/20 dólares por millón de tokens (entrada/salida) y Sonnet 5.6, 2/10, es decir, la mitad. Normalmente es en la ejecución donde se acumula el grueso de los tokens: lectura de archivos, escritura de código, salida de las herramientas. Si se la encargas a Sonnet y reservas Opus para el plan, el gasto baja.

Cuánto baja depende de cómo repartas la sesión entre las dos fases: Anthropic no publica estimaciones. Si la conversación se compacta durante la planificación, también el resumen lo escribe Opus y puede costar más. Para medir el consumo en tiempo real usa [`/context`, en el capítulo 8](08-contexto.md#8-gestión-del-contexto).

#### El principio: no siempre hace falta Opus

Es fácil pensar que conviene usar siempre el mejor modelo. Pero Opus marca la diferencia en el **razonamiento complejo**, no en todas las tareas. Para renombrar una variable, aplicar un patrón ya decidido o hacer un refactor guiado por expresiones regulares, Sonnet es adecuado y más rápido.

> Llamar a Opus para una edición repetitiva es como lanzar la suite completa de tests end-to-end para comprobar el cambio de una constante: pagas tiempo y tokens por una garantía que no necesitas.

#### Cuándo NO hace falta usarlo

- **Tareas sencillas y bien acotadas**: para un bug aislado o un cambio en un único archivo basta Sonnet. Con `opusplan` activo usarías Opus sin necesidad cada vez que entras en Plan Mode por costumbre.
- **Sesiones sin Plan Mode**: si nunca planificas, `opusplan` usa solo Sonnet. Para eso, más vale configurar `sonnet`.
- **Trabajas con suscripción**: Opus está incluido en el plan, así que no ahorras en la factura. Como mucho, consumes más despacio los límites de uso.

#### Disponibilidad

`opusplan` figura en la [tabla oficial de los alias de modelo](https://code.claude.com/docs/en/model-config#model-aliases) junto a `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` y `opus[1m]`. Trabaja con la pareja Opus y Sonnet: no incluye a Fable, que se elige con `fable`. Si no lo encuentras, comprueba la versión con `claude --version` y actualiza con `claude update`.

---

> ← [4. Comandos y atajos esenciales](04-comandos.md) | [Índice](README.md) | [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) →
