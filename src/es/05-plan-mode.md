# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Comandos y atajos esenciales](04-comandos.md) | [Índice](README.md) | [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) →

---

## 5. Plan Mode: pensar antes de escribir

**Plan Mode** es probablemente la funcionalidad más importante que hay que dominar para usar Claude Code con seguridad. Es un modo de solo análisis en el que Claude lee el proyecto, puede lanzar comandos de shell de exploración y propone un plan, pero **no modifica ningún archivo** hasta que tú lo apruebas de forma explícita.

### 5.1 Por qué es importante

Sin Plan Mode, Claude tiende a ejecutar con una rapidez extrema: pides una «pequeña corrección» y te encuentras con 12 archivos modificados en 15 segundos. Plan Mode invierte este flujo, porque te lleva primero a pensar y solo después a ejecutar.

### 5.2 Cómo activarlo

`Shift+Tab` **alterna** entre los modos de permiso (`default → acceptEdits → plan`, luego `bypassPermissions` y `auto` cuando están disponibles, como se explica en la [sección 4.7](04-comandos.md#47-atajos-de-teclado)). Para activar Plan Mode partiendo del modo `default` lo pulsas dos veces: la primera pasa a `acceptEdits`, la segunda a `plan`. Desde `auto`, que a partir de la v2.1.284 es el modo de partida de las sesiones interactivas en todos los planes, la primera pulsación vuelve a `default`, así que hacen falta tres. El estado actual se indica en la barra del prompt como `⏸ plan mode on`. Como alternativa, independientemente del modo actual, puedes usar el comando explícito **`/plan`** para entrar directamente, seguido si quieres de la descripción de la tarea (`/plan corrige el bug de autenticación`).

Plan Mode también se puede elegir desde el principio: `claude --permission-mode plan` arranca esa sesión ya en planificación, mientras que `"defaultMode": "plan"` en `.claude/settings.json` lo convierte en el modo inicial de las sesiones de terminal de ese proyecto.

> **Nota para Windows**: si `Shift+Tab` no cambia de modo, porque el runtime no habilita el modo de entrada VT, el ciclo queda asignado a `Alt+M`; en cualquier caso sigue disponible el comando `/plan`.

### 5.3 Herramientas disponibles en Plan Mode

Claude usa las herramientas de lectura y búsqueda:

- `Read` para leer los archivos; `Glob` y `Grep` para buscar, pero solo en Windows, porque desde la v2.1.117 en macOS, Linux y WSL no forman parte del conjunto por defecto y Claude busca con `find` y `grep` a través de `Bash`
- `WebFetch`, `WebSearch`: búsqueda en línea
- `Agent` (la herramienta que antes se llamaba `Task`): delegar búsquedas a subagents

También **`Bash` está permitido**, para los comandos de exploración, y el tratamiento depende de la sesión. Si el auto mode está disponible y el ajuste `useAutoModeDuringPlan` está activo, como ocurre por defecto, el clasificador del auto mode examina los comandos por ti: los aprobados se ejecutan, los rechazados se bloquean. Si el auto mode no está disponible, o has puesto `useAutoModeDuringPlan` a `false`, los comandos fuera del conjunto integrado de comandos de solo lectura piden tu aprobación.

En cambio, **las modificaciones de archivos quedan bloqueadas** (`Edit`, `Write`, `NotebookEdit`) hasta la aprobación del plan. Hay una única excepción: en las sesiones interactivas de terminal iniciadas con el modo `bypassPermissions` disponible en el ciclo, Claude sigue recibiendo la instrucción de no modificar nada, pero Claude Code ya no aplica los bloqueos.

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

Para inventariar las ocurrencias de `error_log()` Claude lanza `grep` a través de `Bash`: en una sesión con el auto mode disponible, como se explica en la [sección 5.3](#53-herramientas-disponibles-en-plan-mode), el clasificador aprueba por sí solo los comandos de solo lectura y no te pregunta nada.

#### Aprobar (o rechazar) el plan

Cuando el plan está listo, Claude lo presenta y pregunta cómo proceder con un menú de tres opciones:

- **Yes, and use auto mode**: aprueba y continúa en auto mode. Si el auto mode no está disponible para la sesión, la opción pasa a ser **Yes, auto-accept edits**; si has iniciado la sesión con el modo `bypassPermissions` disponible, propone pasar a ese.
- **Yes, manually approve edits**: aprueba, pero cada modificación te pedirá confirmación, una por una.
- **No, keep planning**: se queda en Plan Mode y le dices a Claude qué cambiar.

Antes de elegir puedes pulsar `Ctrl+G` para abrir el plan en tu editor de texto y corregirlo directamente. Si activas el ajuste `showClearContextOnPlanAccept`, en la parte superior del menú aparece una cuarta opción que aprueba el plan y a la vez vacía el contexto acumulado durante la planificación, útil cuando la exploración ha llenado la ventana. Cuidado con `Shift+Tab`: pulsado en Plan Mode **sale sin aprobar** el plan, porque se limita a pasar al siguiente modo del ciclo. Una vez aprobado, para volver a planificar basta con entrar de nuevo con `Shift+Tab` o anteponer `/plan` al siguiente prompt.

### 5.5 opusplan: el modelo adecuado para cada cosa

Plan Mode da lo mejor de sí cuando el modelo tiene una capacidad de razonamiento elevada para analizar un problema complejo. Una vez aprobado el plan, sin embargo, la ejecución suele ser un trabajo más mecánico: aplicar ediciones repetitivas, escribir código de un patrón ya definido, lanzar comandos. No hace falta la misma potencia para las dos fases, y justo de ahí nace la idea que hay detrás de **`opusplan`**.

`opusplan` es un alias de modelo que usa **Opus durante Plan Mode** y **cambia automáticamente a Sonnet en la ejecución**. Lo activas así:

```bash
# Durante una sesión
/model opusplan

# Al arrancar
claude --model opusplan

# En settings.json (persistente)
{ "model": "opusplan" }
```

A partir de ese momento Claude usa Opus cuando entras en `/plan`, y vuelve a Sonnet en cuanto apruebas el plan y se pasa a la acción.

>
> **`opusplan` y la ventana de 1M.** En plan mode, `opusplan` usa la **misma ventana de contexto que el alias `opus`**, no un valor fijo reducido. Lo que eso implica depende del modelo al que apuntan los alias:
>
> - Con los modelos actuales de la API de Anthropic (Opus 5.5 en planificación, Sonnet 5.5 en ejecución, véase la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude)) las dos fases tienen la ventana de 1M nativa, en todos los planes y sin configuración adicional.
> - Si has fijado los alias en modelos que requieren el millón de forma explícita (Opus 4.6 y Sonnet 4.6), o si trabajas a través de un proveedor cloud que expone una ventana más pequeña, la planificación se queda en 200K. Para forzar 1M en **ambas** fases usa el alias **`opusplan[1m]`**, seleccionable también desde `/model` a partir de la v2.1.265 ([fuente oficial](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Como alternativa, `claude --model opus[1m]` (o `/model opus[1m]` en sesión) lo pone todo en Opus a 1M: pagas Opus también en la ejecución, así que resérvalo para los casos que lo justifican (auditorías entre módulos, refactorizaciones que atraviesan decenas de archivos). Para el día a día, `opusplan` sigue siendo la opción adecuada.
>

#### Por qué tiene sentido (economía de tokens)

Opus cuesta **más que Sonnet** por token, tanto en entrada como en salida: en octubre de 2026, en la API de Anthropic, Opus 5.5 cuesta 4/20 dólares por millón de tokens y Sonnet 5.5 2/10, es decir, el doble. Cuánto pesa la planificación sobre el total depende de la mezcla de planificación y ejecución de tu sesión, y Anthropic no publica estimaciones ni porcentajes oficiales; pero es en la ejecución (lectura de archivos, escritura de código, salida de las herramientas) donde suele acumularse el grueso del trabajo mecánico. Dejar que Opus haga el pensamiento pesado solo donde de verdad hace falta, es decir, en la planificación, y delegar la ejecución a Sonnet reduce sensiblemente la factura total sin perder calidad donde importa, con un ahorro apreciable cuando las sesiones están equilibradas entre las dos fases. Para medir el consumo real en tiempo real, véase el comando [`/context` en el capítulo 8](08-contexto.md#8-gestión-del-contexto).

#### El principio: no siempre hace falta Opus

Existe una tendencia extendida a usar «siempre el mejor modelo», dando por hecho que Opus produce mejores resultados en cualquier escenario. No es así: Opus es el mejor modelo **para el razonamiento complejo**, no para cualquier tarea. Para renombrar una variable, aplicar un patrón ya decidido o hacer una refactorización mecánica guiada por expresiones regulares, Sonnet es perfectamente adecuado y mucho más rápido generando la salida.

> Llamar a Opus para una edición repetitiva es como lanzar la suite completa de tests end-to-end para comprobar el cambio de una constante: pagas tiempo y tokens por una garantía que no necesitas.

El principio «el modelo adecuado para cada cosa» es una ventaja, no una limitación: te ayuda a construir sesiones económicamente sostenibles sin sacrificar la calidad en las fases que la requieren.

#### Cuándo NO hace falta usarlo

`opusplan` no siempre es la opción adecuada:

- **Tareas sencillas y bien acotadas**: la corrección de un bug aislado, un cambio en un único archivo. Sonnet por sí solo es más que suficiente, y activar opusplan te haría usar Opus sin necesidad si entras en Plan Mode por reflejo.
- **Sesiones en las que nunca entras en Plan Mode**: opusplan solo tiene sentido si aprovechas `/plan`. Si trabajas siempre en modo directo, usarías solo Sonnet incluso con opusplan activo, y llegados a ese punto más vale configurar `sonnet` directamente.
- **Planes con Opus ya incluido (p. ej. Max)**: si estás en un plan en el que Opus está incluido sin costes marginales extra, el «ahorro» no se materializa en la factura. Sigue siendo útil por disciplina (Opus solo donde hace falta), pero el motivo económico se atenúa.

#### Disponibilidad

`opusplan` es hoy un alias integrado estable, recogido en la [tabla oficial de los alias de modelo](https://code.claude.com/docs/en/model-config#model-aliases) junto a `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` y `opus[1m]`. Hay que tener en cuenta que `opusplan` trabaja sobre la pareja Opus y Sonnet: no involucra a Fable, al que apuntan `fable` y, donde está disponible, `best`. Si no lo encuentras, actualiza Claude Code: `claude --version` y luego `claude update`.

---

> ← [4. Comandos y atajos esenciales](04-comandos.md) | [Índice](README.md) | [6. Prompt engineering: escribir prompts eficaces](06-prompt-engineering.md) →
