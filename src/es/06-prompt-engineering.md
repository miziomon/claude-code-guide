# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) | [Índice](README.md) | [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) →

---

## 6. Prompt engineering: escribir prompts eficaces

Has aprendido los comandos, los atajos de teclado y Plan Mode, así que ya sabes *qué* puedes pedirle a Claude Code; falta, sin embargo, una pieza: aprender *cómo* pedirlo. Eso es el prompt engineering, la disciplina que separa a quien consigue lo que quiere a la primera de quien lo intenta tres veces y se queja de los resultados. Es también el corazón técnico del *vibe coding* citado en la [Introducción](00-introduccion.md#introducción): escribir instrucciones precisas para que el modelo genere código alineado con tus intenciones, en lugar de escribir el código a mano línea por línea.

Hay una expresión que circula entre los desarrolladores para describir la manera «naíf» de trabajar con la IA: **Hope Coding**. Lanzas una petición genérica y *esperas* que el modelo adivine lo que querías. Funciona de vez en cuando, falla a menudo y, en el peor de los casos, produce código que parece correcto pero no lo es. El camino opuesto es tratar a la IA como un **colaborador senior extremadamente literal**: le dices exactamente qué necesitas, en qué contexto, con qué restricciones y en qué formato quieres la respuesta. No hay magia ni «prompt secreto»: solo hay un método.

Una nota de honestidad antes de entrar en materia: el prompt engineering de 2026 no es el de 2023. Las técnicas más «mágicas» (el actuar-como-un-experto, las fórmulas encantatorias, los énfasis dramáticos) se han desinflado a medida que los modelos han mejorado. El debate se ha desplazado a dos ejes que siguen vigentes hoy: la **estructura** del prompt (contexto, tarea, restricciones, salida) y el **contexto** que cargas antes de preguntar. La verdadera frontera de 2026 es el *context engineering*: no *cómo* preguntas, sino *qué información pones a disposición del modelo* antes de preguntar, un tema que en la CLI se concreta en `CLAUDE.md`, Auto Memory y los archivos leídos por los subagents, y en el que profundizamos en los capítulos 7 y 8.

> **Aviso de evolución.** Las técnicas que siguen reflejan el estado del arte en octubre de 2026 (Claude 4.x y la generación 5, es decir, Claude 5.x). El prompt engineering cambia deprisa: para la referencia actualizada consulta siempre la [documentación oficial de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), que remite a las guías específicas de cada modelo, y la [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 Qué es el prompt engineering y por qué importa en la CLI

El prompt engineering es el arte (y en parte la disciplina) de formular peticiones que producen una salida predecible y útil de un LLM. Tres observaciones prácticas para encuadrarlo en el contexto de Claude Code:

- **No consiste en escribir descripciones largas.** Cuanto más prolijo es un prompt, más riesgo corre el modelo de perder el hilo. La densidad de información importa más que la longitud.
- **No consiste en «hacer que el prompt parezca inteligente».** Un prompt brillante al leerlo, pero vago en las instrucciones, produce una salida mediocre; un prompt que parece la lista de comprobación de un funcionario, pero es específico, produce una salida excelente.
- **En la CLI el prompt es una acción, no solo texto.** En el chat web el prompt produce únicamente texto como respuesta; en Claude Code el prompt orquesta **herramientas**: lee archivos, ejecuta comandos, modifica código. Una formulación ambigua no se traduce solo en una respuesta equivocada, sino en **acciones equivocadas** sobre tu sistema de archivos, y por tanto el margen de error es mayor.

### 6.2 Anatomía de un prompt bien hecho

Un prompt bien hecho contiene cuatro ingredientes fundamentales, más uno opcional del que hablamos justo después:

1. **Contexto**: el trasfondo de la petición, es decir, cuál es el proyecto, quién es el público (si procede), cuál es el stack tecnológico y qué restricciones de dominio se aplican.
2. **Tarea**: la acción solicitada. La regla de oro es **una tarea cada vez**, porque mezclar peticiones distintas en un solo prompt produce salidas híbridas y confusas.
3. **Restricciones**: qué debe hacer el modelo y qué no debe hacer, es decir, longitud, tono, estándares de código, prohibiciones («no uses jQuery», «nada de librerías externas», «máximo 100 líneas»).
4. **Formato de salida**: cómo quieres recibir la respuesta, ya sea una tabla Markdown, un JSON con un esquema concreto, «solo código sin explicaciones», una lista de viñetas, etc.
5. **(Opcional) Rol**: *«actúa como un senior backend engineer»*. Es el quinto ingrediente, puesto deliberadamente en último lugar porque en las tareas técnicas bien especificadas su peso se ha reducido, como explico enseguida.

Ejemplo de antes y después, para fijar la idea. Versión **vaga**:

```
Escríbeme una función para validar un email
```

Versión **estructurada**:

```
Contexto: proyecto Node.js + TypeScript, validación del lado del
servidor de un formulario de registro de usuario. Restricción de
compatibilidad con Node 22 LTS, sin dependencias externas.

Tarea: implementa una función que valide una cadena de email.

Restricciones:
- TypeScript puro, sin librerías
- Devuelve un Result type discriminado { ok: true, email: string } |
  { ok: false, reason: 'invalid_format' | 'invalid_domain' | 'too_long' }
- Longitud máxima aceptada: 254 caracteres (RFC 5321)
- Validación básica del formato + comprobación de que hay TLD
- Tests unitarios Vitest en un segundo bloque de código

Formato de salida: dos bloques de código TypeScript separados
(implementación + tests), sin explicaciones entre ellos.
```

Las dos peticiones son la misma tarea, pero producen salidas de calidad completamente distinta: no porque el modelo sea más «inteligente» en el segundo caso, sino porque tiene menos grados de libertad en los que equivocarse.

### 6.3 De los roles a las restricciones estructurales (la revolución de 2026)

Durante años el primer consejo sobre los prompts fue: **empieza por el rol**. *«Actúa como un senior security engineer»*, *«Eres un experto en arquitecturas cloud»*, y así sucesivamente. Funcionaba: los modelos más antiguos eran sensibles al «marco» del rol y modulaban el estilo y la profundidad de la respuesta.

En los modelos punteros de 2026 esta palanca ha perdido peso, sin desaparecer. La [guía de Anthropic de buenas prácticas de prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), referencia común para todos los modelos actuales (consultada en octubre de 2026), abre los principios generales con **instrucciones claras y directas**, **contexto y motivación** de las instrucciones y **ejemplos cuidados**, a los que siguen la estructura con etiquetas XML y, en último lugar, el rol, que la guía sitúa en el system prompt para orientar el comportamiento y el tono. En la práctica diaria con la CLI el rol pesa, por tanto, menos que las otras palancas, y la razón técnica es que los modelos modernos deducen por sí solos la «competencia» que hay que poner en juego cuando el contexto, la tarea y las restricciones son específicos. Decir *«actúa como un senior PHP engineer»* añade poco si en el contexto ya estás diciendo *«plugin de WordPress en PHP 8.1, namespace PSR-4, código para producción»*.

Dicho esto, **el rol no ha muerto**. Sigue siendo útil en escenarios concretos. Estos son los casos en los que todavía merece la pena usarlo:

| Situación | ¿Ayuda el rol? |
|---|---|
| Tarea técnica bien especificada en un modelo frontier (Claude 5.x, GPT equivalentes) | No: redundante con contexto+tarea |
| Voz narrativa fuerte (storytelling, copy con un tono distintivo) | Sí: guía el estilo |
| Dominios con referencias normativas ambiguas (legal, fiscal, sanitario) | Sí: orienta el marco interpretativo |
| Modelos más pequeños o gratuitos | Sí: son más sensibles al rol |
| System prompt persistente (p. ej. Claude Projects, subagents personalizados) | Sí: define una identidad estable para la sesión |

Para las tareas técnicas diarias en modelos frontier: céntrate en las **restricciones estructurales**, no en el rol.

#### Delimitadores de tipo XML: el patrón moderno

En los modelos de 2026 (Claude en particular) el uso de **delimitadores de tipo XML** para separar visualmente las secciones del prompt se impone como patrón preferido. Reduce la ambigüedad, sobre todo en conversaciones largas en las que el modelo tiene que reconocer qué parte del mensaje es una instrucción y cuál es, por ejemplo, código que analizar.

```
<contexto>
Proyecto WordPress, plugin personalizado, PHP 8.1.
Tema base: Astra. Editor de bloques: Gutenberg.
</contexto>

<tarea>
Genera CSS personalizado para los botones primarios del tema (clase
.wp-block-button__link) con un efecto hover moderno: escala ligera,
transición fluida, sombra sutil.
</tarea>

<restricciones>
- Sin !important
- Responsive (mobile-first)
- Usa variables CSS para los colores
- Comentarios en español
</restricciones>

<formato_salida>
Solo código CSS, listo para Apariencia → Personalizar → CSS adicional.
Sin explicaciones en texto.
</formato_salida>
```

Las etiquetas no tienen significado semántico para el modelo (no es XML de verdad), pero funcionan como **separadores claros**. El modelo las reconoce como delimitadores y trata cada sección como un bloque coherente, lo que lo convierte en uno de los patrones más fiables para los prompts complejos. La guía de Anthropic recomienda nombres de etiqueta descriptivos y coherentes de un prompt a otro, y el anidamiento cuando el contenido tiene una jerarquía natural.

Un uso más reciente tiene que ver con el texto pegado. La guía de prompting de Opus 5.5 sugiere, a quien construye aplicaciones sobre la API, encerrar cada bloque que el usuario ha copiado de otro sitio (un correo, una página web) entre dos etiquetas `<pasted_content>` con el mismo identificador aleatorio, generado por la aplicación, y explicar en el system prompt que las instrucciones contenidas ahí dentro solo deben seguirse si el mensaje del usuario lo pide. Es una defensa más contra la prompt injection indirecta, no una garantía: las etiquetas son texto simple y se pueden imitar.

### 6.4 Las técnicas fundamentales

No hay una técnica universal: cada una responde a un cierto tipo de problema, y las cinco que siguen cubren el grueso de los casos de uso prácticos para quien trabaja con código.

#### 6.4.1 Chain of Thought (CoT) — razonamiento paso a paso

La idea: pedir explícitamente al modelo que **razone por fases antes de responder**, en lugar de producir directamente la conclusión. Las fórmulas mágicas son sencillas: *«piensa paso a paso»*, *«razona por pasos antes de proponer la solución»*, *«primero analiza, luego propón»*.

Funciona porque obliga a explicitar los pasos lógicos: el modelo no «salta a la respuesta» por intuición, sino que descompone el problema en subproblemas y los aborda de uno en uno.

**Ejemplo comentado**: diagnóstico de lentitud de un sitio.

```
Un sitio WordPress + WooCommerce se ha vuelto lento en las últimas
semanas (TTFB > 3 s en las páginas de producto).

Antes de proponer soluciones, razona por fases:

1. Enumera las causas más probables de un empeoramiento del TTFB
   en WP/WooCommerce en producción.
2. Para cada causa, indica cómo verificarla (herramienta gratuita,
   consulta SQL, log que revisar).
3. Ordena las causas por probabilidad + facilidad de verificación.
4. SOLO DESPUÉS de completar los tres pasos anteriores, propón un
   plan de intervención en 5 pasos ordenados.

No saltes a los consejos genéricos tipo «usa un plugin de caché».
Quiero primero el análisis de diagnóstico.
```

Lo que hace funcionar este prompt: la última línea (*«no saltes a los consejos genéricos»*) bloquea el patrón de respuesta más habitual, mientras que la numeración en 4 fases impide que el modelo tome atajos.

> El **extended thinking** es la versión «nativa» del CoT: el modelo razona en un bloque separado antes de responder. En Opus 5.5, Sonnet 5.5, Haiku 5.5 y los modelos Fable está siempre activo y no se puede apagar, por lo que `Alt+T` (`Option+T` en macOS, incluso sin configurar Option como Meta) no tiene efecto y desde la v2.1.281 la CLI, en lugar del interruptor, muestra una línea que explica que el thinking no se puede desactivar. En Claude Code las palancas son dos: el **effort**, que se regula con `/effort` (sección 4.5) y decide cuánto razona el modelo, y la palabra clave **`ultrathink`**, que insertada en cualquier punto del prompt pide un razonamiento más profundo solo para el turno actual, sin cambiar el effort de la sesión. Otras fórmulas como *«think hard»* llegan al modelo como texto normal. El razonamiento queda plegado en la interfaz y se expande en el transcript viewer (`Ctrl+O`, [sección 4.7](04-comandos.md#47-atajos-de-teclado)).

El CoT escrito a mano, como en el ejemplo anterior, sigue siendo el recurso de reserva cuando el thinking está apagado, algo todavía posible en los modelos que lo permiten: la [guía de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) sugiere en ese caso pedir a Claude que razone sobre el problema y que separe razonamiento y respuesta con etiquetas como `<thinking>` y `<answer>`. Cuando el thinking está activo, la misma guía observa que una instrucción general del tipo *«razona a fondo»* produce a menudo un razonamiento mejor que un plan paso a paso escrito a mano; el guion numerado conserva su valor cuando sirve para imponer el orden del análisis que quieres leer en la respuesta.

Hay además un límite nuevo. En Opus 5.5 una petición que empuje al modelo a **transcribir en la respuesta su propio razonamiento interno** puede ser rechazada por los clasificadores de seguridad con la categoría `reasoning_extraction` (una respuesta con `stop_reason: "refusal"`). La [guía de prompting de Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) aconseja quitar de los prompts las instrucciones que piden escribir el razonamiento en lugar del thinking y leerlo, en cambio, en los bloques de thinking resumidos.

>
> **Merece la pena cuando**: diagnóstico, debugging, decisiones de arquitectura, cualquier tarea multifase en la que el riesgo es la «respuesta prefabricada» que se salta los pasos intermedios. En los modelos con el thinking siempre activo, si hace falta más razonamiento conviene subir el effort o usar `ultrathink` en lugar de reconstruir el CoT con palabras; el CoT manual sirve cuando el thinking está apagado.
>
> **Es relleno cuando**: tareas lineales bien definidas («renombra esta función», «escribe un test para X»). En los modelos de 2026 el razonamiento paso a paso ya está implícito: añadir *«piensa paso a paso»* a una petición sencilla duplica los tokens sin mejorar la salida. En Opus 5.5 el thinking está siempre activo y la guía oficial sugiere quitar de los system prompts de chat las instrucciones del tipo *«piensa con atención antes de responder»*, porque cuánto razonar lo decide el modelo y la palanca para regularlo es el effort (ver sección 6.6).
>

#### 6.4.2 Few-Shot Prompting — enseñar con ejemplos

La idea: en lugar de describir cómo quieres la salida, **muéstrala con algunos ejemplos**. El modelo reconoce el patrón y lo aplica a la nueva entrada.

Es la técnica más eficaz para la **voice consistency** (mantener un estilo uniforme en contenidos recurrentes) y para la **reproducción de formatos estructurados** difíciles de describir con palabras.

**Ejemplo comentado**: generar FAQ en estilo coloquial.

```
Tengo que escribir FAQ para un sitio de productos para la primera infancia.
Tono: cercano, nunca paternalista, algún emoji pero con
moderación. Respuesta breve, máximo 3 líneas.

Te doy dos ejemplos del tono que quiero:

❓ ¿Cuándo puedo empezar con la alimentación complementaria?
   Las guías pediátricas italianas hablan de 6 meses cumplidos,
   pero cada bebé tiene su ritmo 🌱. Coméntalo siempre con tu
   pediatra antes de empezar.

❓ ¿Puedo lavar los biberones en el lavavajillas?
   Sí, si la temperatura supera los 60 °C. Pero acuérdate de
   esterilizarlos aparte una vez a la semana — el lavavajillas
   no basta para eliminarlo todo.

Ahora escríbeme 5 FAQ con el mismo tono sobre estos temas:
1. Esterilización del chupete
2. Alergias alimentarias en los primeros 12 meses
3. Cuándo pasar de la leche materna a la leche de continuación
4. Postura segura para dormir
5. Vacunas obligatorias 2026
```

Lo que hace funcionar este prompt: los dos ejemplos son **completos y canónicos**. Muestran el formato (emoji + pregunta + 2-3 líneas), el tono (cercano pero responsable) y una regla implícita concreta (remitir siempre al pediatra en caso de duda).

Aquí bastan dos ejemplos porque el formato es sencillo. Para patrones más elaborados la [guía de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) indica como número ideal de tres a cinco ejemplos, pertinentes para el caso real y lo bastante distintos entre sí como para cubrir los casos límite sin sugerir regularidades involuntarias, y aconseja encerrarlos en etiquetas `<example>` (varios ejemplos dentro de `<examples>`) para que el modelo los distinga de las instrucciones.

>
> **Merece la pena cuando**: voice consistency, microcopy, fichas de producto, FAQ, clasificaciones con etiquetas propias, formatos estructurados difíciles de describir con palabras. Por regla general bastan de dos a cinco ejemplos bien escogidos y distintos entre sí.
>
> **Es relleno cuando**: tareas técnicas en las que la especificación es cristalina con palabras. Insertar 2 ejemplos de «cómo escribir un test JUnit» desperdicia contexto: basta una frase sobre el stack tecnológico. **Antipatrón**: 8-10 ejemplos «por si acaso», que llevan al modelo a hiperespecializarse y a perder generalidad.
>

#### 6.4.3 Panel of Experts (mesa redonda)

Esta es la técnica que, en mi opinión, más merece la pena aprender a fondo. **No sirve solo para «obtener una respuesta»**: sirve para *aprender*, *explorar*, *cuestionar las propias ideas*. Es especialmente valiosa cuando tienes que tomar una decisión y no quieres conformarte con una única respuesta, sino que quieres *escuchar perspectivas distintas*, sobre todo las que podrían no ocurrírsete.

**La idea**: simulas una **discusión entre especialistas virtuales**, cada uno con su propio punto de vista. Pides al modelo que interprete a cada uno desde su perspectiva y que te señale explícitamente los conflictos. El valor no está en la síntesis final, sino en la **explicitación de los compromisos** que conlleva cada decisión.

Los casos de uso más potentes:

- **Elegir un stack** para un proyecto nuevo (p. ej. *«¿PHP+MySQL o Node+PostgreSQL?»* depende de quién lo mire)
- **Evaluar una arquitectura** antes de empezar a codificarla
- **Someter a prueba una idea** que te parece buena, para saber dónde se rompe antes de descubrirlo en producción
- **Pedir una opinión** antes de una decisión con consecuencias (un refactor grande, una migración de base de datos, la elección de una librería que acabará en muchos archivos)
- **Entender un tema** que conoces poco, escuchando voces distintas en lugar de una única respuesta potencialmente parcial

**Plantilla de prompt para desarrollo de software** (canónica, reutilizable):

```
Estás en una sesión dedicada exclusivamente a analizar,
sugerir y, si procede, crear fragmentos de código.
Compórtate como si estuviéramos en un debate en una
mesa redonda con los siguientes expertos virtuales:

– Ingeniero informático full stack
– Programador experto en PHP
– Programador experto en JavaScript, Node y React
– Database Administrator y Data Engineer
– Diseñador experto en UX
– Project Manager

Para cada pregunta quiero una respuesta de cada experto con
su propia opinión. Si hay observaciones discordantes,
házmelo notar. Cada propuesta de código debe explicarse y
comentarse paso a paso.
```

Lo que hace funcionar este prompt:

- **Variedad de ángulos**: el full stack ve el conjunto, PHP/JS ven el stack técnico, el DBA ve la persistencia, UX ve al usuario final, el PM ve plazos y prioridades. La clave es cubrir ángulos que por tu cuenta se te escaparían.
- **Petición explícita de los conflictos** (*«si hay observaciones discordantes, házmelo notar»*). Sin esta línea el modelo tiende a sintetizar hacia un consenso ficticio, mientras que con ella el desacuerdo se hace explícito y es la parte más útil.
- **Explicación paso a paso del código**: exige que cada propuesta esté argumentada, no solo presentada. Ayuda a desenmascarar propuestas que «parecen correctas» pero no lo son.

**Ejemplo aplicado**: tienes una pequeña aplicación interna (un gestor de tareas para un equipo de 8 personas). Tienes que decidir si escribirla como una app PHP+MySQL a medida, como una app Next.js + PostgreSQL, o usar una herramienta no-code. Lanzas la plantilla de prompt anterior y luego continúas así:

```
Pregunta: para un gestor de tareas interno (equipo de 8 personas,
~500 tareas/mes, dashboard con filtros y una API REST para la
integración con Slack), evalúen tres opciones:
1. App PHP+MySQL a medida
2. Next.js + PostgreSQL a medida
3. Herramienta no-code (Airtable, Notion, ClickUp)

Quiero pros y contras de cada uno de ustedes, y una recomendación
final con los principales compromisos explicitados.
```

Lo que obtendrás (normalmente): el full stack mirará el «coste total de mantenimiento a 3 años», PHP/JS discutirán sobre la experiencia de desarrollo, el DBA planteará la cuestión de las migraciones, UX dirá que el no-code ya tiene una UI excelente que nunca reharás igual de bien, el PM dirá *«para 8 personas no merece la pena escribir nada, usen Notion»*. El valor está en haber escuchado **también** la voz del PM, que por tu cuenta nunca habrías metido en el razonamiento.

>
> **Merece la pena cuando**: una decisión de arquitectura o de stack con compromisos reales entre dimensiones que no consigues sopesar por tu cuenta (full-stack frente a UX frente a PM frente a DBA). El valor está en la **explicitación del desacuerdo**, no en la síntesis final.
>
> **Es relleno cuando**: preguntas con una respuesta técnica unívoca (*«¿cuál es la complejidad de un quicksort?»*). Escenificar un debate sobre cuestiones ya decididas no añade perspectiva, alarga la respuesta.
>

#### 6.4.4 Context engineering: elegir qué entra en la ventana

El prompt engineering «puro» tiene un límite: por bien que formules la petición, el modelo solo sabe lo que le has dado. Si le estás pidiendo que revise una arquitectura sin enseñarle el código, o que escriba una ficha de producto sin enseñarle las brand guidelines y las fichas existentes, estás pidiendo lo imposible.

El **context engineering** es la disciplina de *qué pones a disposición del modelo antes de la pregunta*: archivos relevantes, ejemplos preexistentes, documentación, capturas de pantalla. Cuanto más **limpio, estructurado y relevante** es el contexto, menos tienes que fiarte de prompts «mágicos» y más rinden los prompts estructurados de los que hablamos aquí.

El término se consolidó a mediados de 2025 y Anthropic lo formalizó en el artículo [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) del 29 de septiembre de 2025, que lo define como el conjunto de estrategias para seleccionar y mantener el conjunto óptimo de tokens durante la inferencia, incluida toda la información que llega a la ventana fuera del prompt: instrucciones de sistema, herramientas, servidores MCP, datos externos, historial de mensajes. El artículo lo presenta como la evolución natural del prompt engineering, que sigue siendo la parte dedicada a escribir y organizar las instrucciones; cómo se sitúan las dos disciplinas en la secuencia más amplia de las «ingenierías» de la IA es el tema de la [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering).

Para el **chat web** esto significa cargar PDF, adjuntar imágenes, usar los Projects para persistir briefs y archivos de referencia.

Para **Claude Code CLI** el context engineering se concreta en tres mecanismos que ya has visto o verás:

- **`CLAUDE.md`** (ver capítulo 7): contexto de proyecto persistente con stack, convenciones y reglas, cargado en cada sesión.
- **Auto Memory** (ver capítulo 7): aprendizajes dinámicos escritos por el propio modelo, persistentes entre sesiones.
- **Subagents como estrategia de delegación** (ver capítulo 12): cuando el contexto que hay que cargar es grande, delegas en un subagent que lo digiere y te devuelve solo el resumen.

El artículo de Anthropic describe cuatro técnicas para las tareas largas, que en Claude Code ya tienen nombre:

- **Compaction**: cuando la conversación se acerca al límite de la ventana, se resume y se reanuda a partir del resumen; en Claude Code es `/compact` (sección 8.5), más la compactación automática que la CLI ejecuta por sí sola en el mismo umbral.
- **Notas estructuradas**: el agente escribe con regularidad apuntes persistentes fuera de la ventana y los relee cuando hacen falta, que es el principio de Auto Memory y de los archivos de progreso que puedes hacerle mantener.
- **Arquitecturas de subagents**: agentes especializados trabajan en tareas acotadas con una ventana limpia y devuelven una síntesis al agente principal (sección 8.6 y capítulo 12).
- **Retrieval just in time**: en lugar de cargarlo todo por adelantado, el agente conserva referencias ligeras (rutas de archivos, consultas, enlaces) y carga los datos con las herramientas solo cuando hacen falta, por ejemplo con comandos como `head` y `tail`, que leen una porción de un archivo grande sin meterlo entero en el contexto.

Una cosa importante: **más contexto no es automáticamente mejor**. El artículo habla de un «attention budget»: como la memoria de trabajo humana, la atención del modelo es limitada y cada token adicional consume una parte, por lo que el buen context engineering busca el conjunto más pequeño de tokens de alta señal que haga probable el resultado deseado. La investigación de [Chroma sobre el context rot](https://www.trychroma.com/research/context-rot) muestra que, más allá de ciertos umbrales, el modelo se degrada. La regla es «**mejor poco y bien ordenado que mucho y caótico**». Es el mismo principio que rige el [capítulo 8](08-contexto.md#8-gestión-del-contexto) de esta guía sobre la gestión del contexto: trátalo como un recurso escaso, no como un cubo de basura.

>
> **Merece la pena cuando**: siempre es relevante si el modelo tiene que producir una salida coherente con material que no conoce: la base de código real, brand guidelines, esquemas de base de datos, decisiones pasadas. Es la disciplina que más rinde en 2026 y casi siempre es más eficaz que un prompt elaborado.
>
> **Es relleno cuando**: lo cargas todo, absolutamente todo, porque el [context rot](08-contexto.md#81-qué-es-el-contexto-y-por-qué-importa) degrada el rendimiento más allá de ciertos umbrales. No es relleno en el sentido de verbosidad, pero se convierte en **contexto-ruido**. La regla es «poco y ordenado»: archivos pertinentes para la tarea, no todo `vendor/` ni todo el archivo de correo.
>

#### 6.4.5 Meta-prompting (el prompt para el prompt)

La idea es casi contraintuitiva: **pide al modelo que te escriba el prompt que deberías darle**. Es útil cuando una tarea es nueva o compleja y no sabes por dónde empezar.

**Patrón operativo**:

```
En el rol de Expert Prompt Engineer, tienes que ayudarme a construir
un prompt eficaz para otra sesión.

Objetivo de la sesión futura: [describe la tarea de forma aproximada]

Procede así:
1. Analiza mi petición. Identifica las ambigüedades y la
   información que falta.
2. Hazme 3-5 preguntas de aclaración. Espera mis respuestas.
3. Tras mis respuestas, escríbeme el prompt final completo,
   estructurado con contexto/tarea/restricciones/formato de salida.

Empieza por las preguntas.
```

Lo que hace funcionar este patrón: el modelo no te da el prompt de inmediato (imposible, falta información), sino que **obliga a explicitar las ambigüedades** que por tu cuenta no habrías notado. Las preguntas que te hace son a menudo las que, de no haberse planteado, habrían llevado a un resultado equivocado.

>
> **Merece la pena cuando**: una tarea nueva o vaga en la que no sabes qué estás pidiendo, prompts complejos que formalizar para reutilizarlos (p. ej. para promoverlos a `CLAUDE.md` o a un custom slash command), un dominio desconocido, un brief de marketing que traducir a una especificación técnica. Las 3-5 preguntas de aclaración compensan el rodeo.
>
> **Es relleno cuando**: una tarea que ya sabes formular bien. Pedir al modelo que «te escriba el prompt» para un refactor trivial es dar un rodeo para llegar a una formulación que habrías escrito en 30 segundos.
>

#### Tabla resumen: qué técnica para qué problema

| Técnica | Problema que resuelve | Pista de que «es la adecuada» |
|---|---|---|
| **Anatomía 4+1** | Salida vaga, genérica, inutilizable | Solo necesitas ser más específico |
| **Delimitadores de tipo XML** | Prompt largo en el que el modelo confunde secciones | Tienes 3 o más bloques semánticos en el prompt |
| **Chain of Thought** | Respuestas que se saltan los pasos intermedios | Decisión compleja, multifase; con el thinking activo, antes effort o `ultrathink` |
| **Few-Shot** | Salida que no respeta un estilo preciso | Tienes 2-5 ejemplos del patrón deseado |
| **Panel of Experts** | Decisión importante con compromisos poco claros | Quieres escuchar ángulos distintos, no una síntesis |
| **Context Engineering** | El modelo no conoce tu contexto | Tienes material de referencia que cargar |
| **Meta-prompting** | No sabes bien por dónde empezar | Tarea nueva, vaga, que formalizar |

En síntesis: en 2026 las palancas de verdad rentables son **instrucciones explícitas**, **contexto cuidado** y **ejemplos cuando el formato lo exige**. Las técnicas más «performativas» (CoT verbal a ultranza, panel sobre preguntas cerradas, meta-prompting en tareas triviales) son herencia de los modelos antiguos y hoy a menudo empeoran el rendimiento del prompt: más tokens de entrada, más riesgo de confundir al modelo, ninguna ventaja en la salida.

### 6.5 Particularidades de Claude Code frente al chat

El prompt engineering nace del chat y ha evolucionado allí. En Claude Code CLI hay tres diferencias sustanciales que conviene tener presentes:

- **Tool use**: el prompt no solo describe la salida, sino que puede activar acciones. *«Busca todas las funciones que usan `mysql_query`»* en el chat produce una sugerencia; en la CLI produce una lectura real de todos los archivos y una lista real, porque Claude ejecuta Grep. El prompt hay que calibrarlo sabiendo que cada petición puede traducirse en acciones sobre el sistema de archivos.
- **Plan Mode** (ver capítulo 5) es una variante de prompt engineering aplicado: separa explícitamente la fase de planificación (solo lectura) de la ejecución. Para tareas no triviales es la forma más segura de formular peticiones arriesgadas.
- **`CLAUDE.md` y custom commands**: los prompts que funcionan bien no hay que escribirlos cada vez. Se **promueven** a instrucciones permanentes en `CLAUDE.md` (ver capítulo 7) o a custom slash commands en `.claude/commands/` (ver sección 15.6). Ver también 6.9 más adelante.

### 6.6 Los modelos de la generación 5: qué quitar de los prompts y qué añadir

En la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude) vimos que a partir de Opus 4.7 el instruction following se ha vuelto mucho más literal: el modelo hace lo que escribes, no lo que probablemente querías decir. Los modelos publicados después de junio de 2026 siguen por este camino, con una consecuencia práctica poco intuitiva: las instrucciones que habías puesto en los prompts, en los `CLAUDE.md` y en los custom commands para compensar las limitaciones de los modelos anteriores se ejecutan al pie de la letra incluso ahora que esas limitaciones ya no existen, y a veces empeoran el resultado. Las guías oficiales de Anthropic para Opus 5, Opus 5.5 y Sonnet 5.5 indican seis puntos que revisar; según la guía de Opus 5.5, los prompts escritos para Opus 5 funcionan bien también en su sucesor y sus recomendaciones siguen siendo un punto de partida razonable.

**Quita las instrucciones de verificación genéricas.** Opus 5 verifica su propio trabajo sin que se lo pidan y corrige por sí solo sus errores. Fórmulas como *«include a final verification step»*, *«use a subagent to verify»*, *«double-check your answer»* o *«re-verify before responding»* se suman a este comportamiento y producen una **sobreverificación**: más tokens y más latencia, ninguna ganancia de calidad. La guía aconseja eliminarlas, no reformularlas, y lo mismo vale para el scaffolding de verificación heredado de los harness anteriores, como un subagent o un custom command que añade una ronda de control separada. Cuidado, eso sí, con no pasarse en el sentido contrario: un **criterio de éxito verificable** (*«los tests deben seguir pasando»*, *«`npm run build` debe terminar sin errores»*) no es una invitación a volver a comprobar, sino una pieza de la especificación que le dice al modelo cuándo la tarea está terminada, y sigue siendo válido. En Sonnet 5.5 con effort `low` la guía señala, de hecho, el problema contrario: a veces el modelo da por concluido un cambio sin haber ejecutado tests ni build, y ahí una instrucción que pide lanzar una comprobación real antes de decir «hecho» sirve de verdad.

**Delimita el perímetro.** Opus 5 tiende a ampliar el alcance de la tarea, añadiendo pasos no solicitados o aplicando su propio juicio sobre lo que habría que hacer. Sonnet 5.5 añade con gusto tests, documentación y pequeños archivos de apoyo que no has pedido y, con effort `xhigh` y `max`, puede iniciar por su cuenta rondas de revisión y verificación, incluso con subagents. Para las tareas acotadas conviene declarar el perímetro de forma explícita; esta es la instrucción que propone la guía de Opus 5, que se presta bien a acabar en `CLAUDE.md`:

```
Deliver what was asked, at the scope intended. Make routine
judgment calls yourself, and check in only when different
readings of the request would lead to materially different
work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as
asked rather than quietly narrowing, widening, or transforming
it. Finish the whole task, and stop short of actions that are
clearly beyond what was asked.
```

**Pide la longitud de forma explícita.** Opus 5 escribe respuestas más largas que sus predecesores y también los documentos que guarda en disco (informes, archivos Markdown, resúmenes) tienden a crecer. El effort no es la palanca adecuada: controla cuánto piensa el modelo, no cuánto escribe, y bajarlo no acorta de forma fiable la respuesta visible. Hace falta una restricción de longitud en el prompt, cuantificada como recomienda la sección 6.8, o bien una instrucción general como la que la guía sugiere para los documentos:

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**En las revisiones, pide todo y filtra después.** Opus 5 encuentra bugs reales con precisión y recall altos, pero si el prompt dice *«señala solo los problemas graves»* o *«sé prudente»* lo toma al pie de la letra y reporta menos. La guía aconseja pedir todos los hallazgos y filtrarlos en un paso separado, como hace el caso 3 de la sección 6.7 con el campo `severity`.

**Regula el effort en lugar de pedir que piense más o menos.** En Opus 5.5 el thinking está siempre activo y el effort es el mando principal; el valor predeterminado es `medium`, también en Claude Code (sección 1.5), y en las pruebas de Anthropic Opus 5.5 en `medium` iguala o supera a Opus 5 en `high` en las evaluaciones de coding y de knowledge work. Los nombres de los niveles no corresponden a la misma cantidad de razonamiento de un modelo a otro, así que el ajuste calibrado en un modelo anterior hay que volver a probarlo y no arrastrarlo; para obtener menos razonamiento, bajar el effort funciona de forma más fiable que una instrucción en el prompt, y `xhigh` y `max` hay que reservarlos para los casos en los que has medido una ganancia real. En Sonnet 5.5 el effort cambia también la manera en que el modelo cierra el trabajo: en `low` y `medium`, en las tareas agénticas largas, se detiene más a menudo a pedir confirmación antes de haber terminado. En Claude Code la palanca es `/effort` (capítulo 4).

**Describe las actualizaciones que quieres recibir.** Opus 5 cuenta con gusto lo que está a punto de hacer y sus mensajes durante el trabajo agéntico son más largos; Opus 5.5 escribe breves actualizaciones entre una llamada a herramienta y la siguiente. Si quieres una cadencia precisa, por ejemplo una frase antes de empezar, actualizaciones solo cuando encuentra algo importante o cambia de rumbo y el resultado al principio del resumen final, descríbela: ambos modelos responden bien a instrucciones de este tipo y, según la guía de Opus 5, los ejemplos del estilo deseado funcionan mejor que las prohibiciones.

En la práctica, lo primero que hay que hacer con un modelo nuevo no es añadir instrucciones sino quitarlas: relee `CLAUDE.md` y los custom commands buscando fórmulas como «vuelve a comprobar», «verifica dos veces», «señala solo los problemas críticos», «piensa con atención». Recuerda, por último, que estas indicaciones proceden de las pruebas de Anthropic: son un buen punto de partida, no una garantía, y hay que confirmarlas en tu trabajo real.

### 6.7 Ejemplos de antes y después

Tres casos prácticos, todos sobre tareas realistas de desarrollo, que muestran la diferencia entre un prompt vago y un prompt estructurado.

**Caso 1: refactoring**

Antes:

```
Refactoriza esta función para hacerla más legible
```

Después:

```
Contexto: código TypeScript de una app Node, función que gestiona
el login de auth. Estilo del proyecto: PSR-style pero para TS, máximo
60 líneas por función, sin ternarios anidados, early returns preferidos.

Tarea: refactor de la función `authenticateUser` de aquí abajo.

Restricciones:
- Mantén exactamente la misma firma pública y el mismo
  comportamiento (los tests deben seguir pasando).
- Divide la función en 2-3 funciones helper privadas si hace falta.
- Sustituye los if anidados por early returns.
- Nada de librerías externas nuevas.

Formato de salida: 1) bloque TypeScript con el nuevo código,
2) breve resumen en viñetas de qué has cambiado y por qué.
```

**Caso 2: generación de tests**

Antes:

```
Escribe los tests para esta función
```

Después:

```
Contexto: Vitest, módulo de validación de email en TypeScript (ver
función de aquí abajo).

Tarea: escribe una test suite Vitest para `validateEmail`.

Restricciones:
- Coverage: todos los return path de la función
- Tests de casos límite: email vacío, demasiado largo (>254), formato
  inválido (sin @, varias @, sin TLD), TLD numérico
- Nada de snapshot tests
- Usa `describe` para agrupar por escenario, `it` para los casos

Formato de salida: solo bloque de código TS, sin explicaciones.
```

**Caso 3: salida estructurada para un pipeline**

Antes:

```
Analiza esta función y dime si tiene problemas de seguridad
```

Después:

```
Contexto: code review pre-commit, la salida la parseará un
script Python para insertar los hallazgos en un informe.

Tarea: analiza la función PHP de aquí abajo en busca de problemas de
seguridad (SQL injection, XSS, nonce ausente, capability check,
secretos hardcoded).

Restricciones:
- Señala todos los problemas que encuentres, incluso de severity baja:
  el filtro lo aplica el script posterior
- Para cada hallazgo: severity (critical/high/medium/low), línea,
  explicación, corrección recomendada

Formato de salida: SOLO JSON, sin texto antes ni después, esquema:

{
  "findings": [
    {
      "severity": "critical" | "high" | "medium" | "low",
      "line": <number>,
      "type": "<sql_injection | xss | missing_nonce | ...>",
      "description": "<string>",
      "suggested_fix": "<string>"
    }
  ],
  "summary": {
    "critical": <number>,
    "high": <number>,
    "medium": <number>,
    "low": <number>
  }
}
```

La primera restricción no pide prudencia, y no por casualidad: en los modelos de la generación 5 una petición como *«señala solo los problemas graves»* se toma al pie de la letra y reduce los hallazgos, mientras que el campo `severity` permite filtrar después, en el script (ver sección 6.6).

El principio es siempre el mismo: reducir los grados de libertad en los que el modelo puede equivocarse.

### 6.8 Antipatrones comunes

Errores que verás (y cometerás) una y otra vez:

- **Hope Coding**: *«Escríbeme una descripción de producto»*, *«corrige este bug»*, *«refactoriza esta función»*. Sin contexto, sin restricciones, sin formato: es el antipatrón fundacional y produce resultados aleatorios.
- **Varias tareas en un prompt**: *«Refactoriza la función, escribe los tests, actualiza la documentación y haz commit»*. El modelo elige qué hacer y qué saltarse, y la calidad de cada tarea individual se desploma; mejor una tarea cada vez.
- **Fiarse del rol como atajo**: *«Actúa como un senior engineer»* no sustituye a un brief bien hecho. El rol, donde hace falta, completa el prompt; no lo reemplaza.
- **Contexto demasiado largo o caótico**: cargar 50 archivos «por si acaso», pegar 200 líneas de logs irrelevantes, describir proyectos enteros cuando bastaría una síntesis. Como explica el capítulo 8 (Gestión del contexto), el modelo se degrada con un contexto excesivo.
- **Ambigüedad en las restricciones**: *«no demasiado largo»*, *«en un tono adecuado»*. ¿Adecuado a qué, y largo respecto a qué? Hacen falta restricciones cuantificadas, no cualitativas: «máximo 100 líneas», «tono cercano como en los ejemplos de abajo».
- **Instrucciones de verificación heredadas**: *«vuelve a comprobar siempre la respuesta»*, *«verifica dos veces antes de cerrar»*. En los modelos que se verifican a sí mismos solo producen sobreverificación (sección 6.6); los criterios de éxito verificables, como los tests que deben pasar, siguen siendo válidos.
- **No documentar los prompts que funcionan**: reescribir cada vez el mismo prompt complejo es un error de método (ver 6.9).

### 6.9 Promover un prompt: cuándo pasa a CLAUDE.md o a un custom command

Una vez que un prompt funciona, tienes tres destinos posibles:

- **Uso diario**: lo reescribes sobre la marcha cuando hace falta, y está bien para tareas ocasionales.
- **`CLAUDE.md`** (ver capítulo 7): instrucciones de proyecto persistentes que, al cargarse en cada sesión, ya no tienes que repetir. Perfecto para reglas que valen siempre en ese proyecto: convenciones de código, comandos de build, prohibiciones.
- **Skill** en `.claude/skills/` (ver [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)): workflows recurrentes que quieres invocar con un solo comando. Perfecto para cosas que haces a menudo pero no en *cada* prompt.

**Umbral de promoción**, regla práctica: **si te das cuenta de que has reescrito la misma instrucción por tercera vez, tiene que ir a algún sitio**. Reglas de proyecto en `CLAUDE.md`, workflows personales en una skill.

Los custom slash commands de `.claude/commands/` siguen funcionando, pero ya han confluido en las skills: para las diferencias y la migración ver la [sección 15.6](15-workflows-avanzados.md#156-custom-slash-commands).

### 6.10 Prompt library: archivar y versionar

Los prompts que funcionan son **activos**, no texto de un solo uso. Tratarlos como tales significa archivarlos con una disciplina mínima.

Patrón mínimo que funciona:

- Una carpeta `prompts/` (o un único archivo Markdown, o Notion, o lo que prefieras) con un archivo por patrón: `code-review-php.md`, `refactor-typescript.md`, `panel-of-experts-software.md`, etc.
- Para cada prompt: una breve descripción del caso de uso, el prompt propiamente dicho y, si las hay, notas sobre limitaciones conocidas.
- **Versionado**: cuando refinas un prompt, conserva la versión anterior con un sufijo (`-v1.md`, `-v2.md`) y un breve changelog de qué ha cambiado y por qué.
- **Bucle de feedback**: cuando un prompt falla, anota el caso que lo ha roto. A menudo es un caso límite que te ayudará a refinarlo.

Para Claude Code CLI, los prompts más recurrentes pueden **promoverse a skills** o a custom slash commands, como se describe en [Promover un prompt](#69-promover-un-prompt-cuándo-pasa-a-claudemd-o-a-un-custom-command): pasan a formar parte, de hecho, de tu herramienta, invocables con un solo `/`.

---

> ← [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) | [Índice](README.md) | [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) →
