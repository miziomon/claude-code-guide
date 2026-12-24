# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) | [Índice](README.md) | [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) →

---

## 6. Prompt engineering: escribir prompts eficaces

Conoces los comandos, los atajos y Plan Mode: sabes *qué* puedes pedirle a Claude Code. Ahora veamos *cómo* pedirlo. Eso es el prompt engineering, y a menudo decide si obtienes el resultado a la primera o después de tres intentos. Es también la base técnica del *vibe coding* del que habla la [Introducción](00-introduccion.md#introducción). Ahí no escribes el código línea por línea: escribes instrucciones precisas y el modelo genera el código que tenías en mente.

La forma ingenua de trabajar con la IA tiene un nombre, **Hope Coding**. Lanzas una petición genérica y *esperas* que el modelo adivine. De vez en cuando funciona, a menudo no, y en los peores casos produce código que parece correcto y no lo es. Trata a la IA, en cambio, como a un colaborador senior que se lo toma todo al pie de la letra. Dile qué necesitas, en qué contexto, con qué restricciones y en qué formato quieres la respuesta.

El prompt engineering de 2026 no es el de 2023. Las fórmulas mágicas y el «actúa como un experto» cuentan menos, porque los modelos han mejorado. Siguen siendo importantes dos cosas: la **estructura** del prompt (contexto, tarea, restricciones, salida) y la información que pones a disposición del modelo antes de preguntar. La segunda se llama *context engineering*. En Claude Code pasa por `CLAUDE.md`, Auto Memory y los archivos que leen los subagents, y la vemos a fondo en los capítulos 7 y 8.

> **Cuánto duran estos consejos.** Las técnicas que siguen reflejan el estado del arte en diciembre de 2026 (Claude 4.x y la generación 5, es decir, Claude 5.x) y cambian deprisa. Para las novedades consulta la [documentación oficial de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), que remite a las guías de cada modelo, y la [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 Qué es el prompt engineering y por qué importa en la CLI

El prompt engineering es la técnica de escribir peticiones que producen resultados previsibles y útiles de un LLM. Con Claude Code ten presentes tres cosas:

- **Un prompt largo no es un prompt mejor.** Si es prolijo, el modelo corre el riesgo de perder el hilo. Lo que cuenta es cuánta información útil contiene.
- **Un prompt brillante no basta.** Si es vago, el resultado es mediocre. Una lista de comprobación aburrida pero específica funciona mucho mejor.
- **En la CLI el prompt es una acción.** En el chat web solo obtienes texto. Claude Code, en cambio, usa **herramientas**: lee archivos, ejecuta comandos, modifica código. Una petición ambigua puede producir, por tanto, acciones equivocadas en tu sistema de archivos, no solo una respuesta equivocada.

### 6.2 Anatomía de un prompt bien hecho

Un prompt bien hecho tiene cuatro ingredientes, más uno opcional:

1. **Contexto**: cuál es el proyecto, quién es el público (si hace falta), qué stack usas y qué restricciones de dominio hay.
2. **Tarea**: la acción que pides. Pide una tarea cada vez: si mezclas peticiones distintas, el resultado es confuso.
3. **Restricciones**: qué debe hacer el modelo y qué no. Por ejemplo, longitud, tono, estándares de código y prohibiciones («no uses jQuery», «nada de bibliotecas externas», «máximo 100 líneas»).
4. **Formato de salida**: una tabla Markdown, un JSON con un esquema concreto, «solo código sin explicaciones», una lista de viñetas.
5. **(Opcional) Rol**: «actúa como un senior backend engineer». Es el último porque en las tareas técnicas bien especificadas pesa poco, como explica la sección siguiente.

Aquí tienes la misma petición escrita de dos maneras. Versión vaga:

```
Escríbeme una función para validar un email
```

Versión estructurada:

```
Contexto: proyecto Node.js + TypeScript, validación del lado del
servidor de un formulario de registro de usuario. Restricción de
compatibilidad con Node 22 LTS, sin dependencias externas.

Tarea: implementa una función que valide una cadena de email.

Restricciones:
- TypeScript puro, sin bibliotecas
- Devuelve un Result type discriminado { ok: true, email: string } |
  { ok: false, reason: 'invalid_format' | 'invalid_domain' | 'too_long' }
- Longitud máxima aceptada: 254 caracteres (RFC 5321)
- Validación básica del formato + comprobación de que hay TLD
- Tests unitarios Vitest en un segundo bloque de código

Formato de salida: dos bloques de código TypeScript separados
(implementación + tests), sin explicaciones entre ellos.
```

La tarea es la misma, pero la segunda versión da un resultado mucho mejor. El modelo no se ha vuelto más inteligente: tiene menos ocasiones de equivocarse.

### 6.3 De los roles a las restricciones estructurales (la revolución de 2026)

Durante años el primer consejo sobre los prompts fue empezar por el rol: «actúa como un senior security engineer», «eres un experto en arquitecturas cloud». Con los modelos de entonces funcionaba, porque el rol cambiaba el estilo y la profundidad de la respuesta.

Con los modelos punteros de 2026 el rol cuenta menos. La [guía de Anthropic de buenas prácticas de prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) vale para todos los modelos actuales (consultada en diciembre de 2026). Pone en primer lugar las **instrucciones claras y directas**, después el contexto con el motivo de las instrucciones, los ejemplos cuidados y las etiquetas XML. El rol viene después, y la guía lo sitúa en el system prompt para orientar el comportamiento y el tono.

El motivo es sencillo: si el contexto, la tarea y las restricciones son específicos, el modelo entiende por sí solo qué competencia hace falta. Si ya has escrito «plugin de WordPress en PHP 8.1, namespace PSR-4, código para producción», añadir «actúa como un senior PHP engineer» cambia poco.

En algunos casos el rol sigue siendo útil:

| Situación | ¿Ayuda el rol? |
|---|---|
| Tarea técnica bien especificada en un modelo puntero (Claude 5.x, GPT equivalentes) | No: repite el contexto y la tarea |
| Voz narrativa fuerte (storytelling, copy con un tono distintivo) | Sí: guía el estilo |
| Dominios con referencias normativas ambiguas (legal, fiscal, sanitario) | Sí: orienta la interpretación |
| Modelos más pequeños o gratuitos | Sí: son más sensibles al rol |
| System prompt persistente (p. ej. Claude Projects, custom subagents) | Sí: da una identidad estable a la sesión |

Para el trabajo técnico de todos los días, céntrate en las restricciones.

#### Delimitadores de tipo XML: el patrón moderno

Cuando el prompt tiene varias partes, sepáralas con **etiquetas de estilo XML**. El modelo distingue mejor las instrucciones del resto, por ejemplo del código que tiene que analizar. Es útil sobre todo en las conversaciones largas.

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

Los nombres de las etiquetas los eliges tú: no es XML de verdad, solo sirven para separar los bloques. La guía de Anthropic recomienda nombres descriptivos y coherentes de un prompt a otro. Si el contenido tiene una jerarquía natural, puedes anidarlas.

Las etiquetas sirven también para el texto pegado, si construyes aplicaciones sobre la API. La [guía de Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) sugiere encerrar cada bloque copiado de otro sitio (un correo, una página web) entre dos etiquetas `<pasted_content>`. Las dos etiquetas llevan el mismo identificador aleatorio, generado por la aplicación. En el system prompt explicas después que las instrucciones que haya ahí dentro solo se siguen si el usuario lo pide en su mensaje. Es una defensa más contra la prompt injection indirecta, pero no una garantía: las etiquetas son texto simple y se pueden imitar.

### 6.4 Las técnicas fundamentales

Cada técnica resuelve un cierto tipo de problema. Estas cinco cubren la mayoría de los casos de quien trabaja con código.

#### 6.4.1 Chain of Thought (CoT) — razonamiento paso a paso

Pide al modelo que **razone por fases antes de responder**. Bastan fórmulas sencillas: «piensa paso a paso», «primero analiza, luego propón». El modelo descompone el problema y aborda una parte cada vez, en lugar de saltar enseguida a la conclusión.

Un ejemplo, el diagnóstico de un sitio lento:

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

La numeración en 4 fases impide que el modelo tome atajos. La penúltima línea («no saltes a los consejos genéricos») bloquea la respuesta más habitual.

> El **extended thinking** es la versión del CoT integrada en el modelo, que razona en un bloque separado antes de responder. En Opus 5.5 y posteriores, Sonnet 5.5 y posteriores, Haiku 5.5 y los modelos Fable está siempre activo. Ni siquiera `Alt+T` (`Option+T` en macOS) lo apaga.
>
> En Claude Code tienes dos palancas. La primera es el **effort**: lo regulas con `/effort` (sección 4.5) y vale también para los turnos siguientes. La segunda es la palabra **`ultrathink`**, que escribes en cualquier punto del prompt. Desde la v2.1.311 lleva solo ese turno a effort `xhigh`, y después se vuelve al nivel anterior (en VS Code desde la v2.1.316). Funciona en Opus 5.5 y posteriores, Sonnet 5.5 y posteriores, Haiku 5.5, Fable 5.1 y posteriores: la palabra se colorea cuando tiene efecto. En los demás modelos solo añade una instrucción al prompt. Fórmulas como «think hard» son texto normal.
>
> El razonamiento queda plegado en la interfaz. `Ctrl+O` abre el transcript ([sección 4.7](04-comandos.md#47-atajos-de-teclado)), pero para leer los resúmenes del thinking tienes que configurar `showThinkingSummaries: true` en `settings.json`.

El CoT escrito a mano todavía sirve cuando el thinking está apagado, algo posible, por ejemplo, en Opus 5, Sonnet 5 y Haiku 4.5. En ese caso la [guía de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) aconseja hacer que Claude razone sobre el problema y pedir la respuesta final en una etiqueta `<answer>`. Con el thinking activo, en cambio, un simple «razona a fondo» rinde a menudo más que un plan escrito a mano. El guion numerado sigue siendo útil cuando quieres decidir tú el orden del análisis que leerás en la respuesta.

Pero no pidas al modelo que **transcriba su propio razonamiento interno**. En los modelos recientes los filtros de seguridad pueden rechazar la petición: quien usa la API recibe `stop_reason: "refusal"` con la categoría `reasoning_extraction`. La [guía de Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) aconseja dejar el razonamiento en los bloques de thinking. Siempre puedes pedir una breve explicación de la respuesta o un resumen de lo que ha hecho.

>
> **Merece la pena cuando**: diagnóstico, debugging, decisiones de arquitectura y otros trabajos de varias fases, donde el riesgo es una respuesta prefabricada. Si el thinking está siempre activo y necesitas más razonamiento, sube el effort o usa `ultrathink`.
>
> **Es relleno cuando**: tareas sencillas y bien definidas («renombra esta función», «escribe un test para X»). Para la [documentación de Claude Code](https://code.claude.com/docs/en/best-practices) «think step by step» es texto normal. Puede empujar un poco a Claude, pero no más allá del nivel de effort configurado (véase la sección 6.6).
>

#### 6.4.2 Few-Shot Prompting — enseñar con ejemplos

En lugar de describir el resultado, **muéstralo con algunos ejemplos**. El modelo reconoce el esquema y lo aplica a la nueva entrada. Es la técnica más eficaz para mantener el mismo estilo en contenidos recurrentes y para obtener formatos difíciles de describir con palabras.

Un ejemplo, las FAQ en tono coloquial:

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

Los dos ejemplos son completos. Muestran el formato (emoji, pregunta, 2-3 líneas), el tono (cercano pero responsable) y una regla que no está escrita: en caso de duda, remite al pediatra.

Aquí el formato es sencillo y bastan dos ejemplos. Para los casos más complejos la [guía de Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) aconseja de tres a cinco. Deben parecerse al caso real y ser lo bastante distintos entre sí para cubrir los casos límite; si no, el modelo aprende regularidades que no querías. Enciérralos en etiquetas `<example>` (varios ejemplos dentro de `<examples>`), así no se confunden con las instrucciones.

>
> **Merece la pena cuando**: tono de voz, microcopy, fichas de producto, FAQ, clasificaciones con etiquetas propias, formatos difíciles de explicar. Normalmente bastan de dos a cinco ejemplos bien elegidos.
>
> **Es relleno cuando**: tareas técnicas que ya quedan claras con palabras. Para un test JUnit basta indicar el stack en una frase: 2 ejemplos desperdician contexto. Evita también los 8-10 ejemplos «por si acaso», porque el modelo acaba copiándolos y pierde generalidad.
>

#### 6.4.3 Panel of Experts (mesa redonda)

En mi opinión, es la técnica que más merece la pena aprender a fondo. Simulas una **discusión entre especialistas virtuales**, cada uno con su propio punto de vista, y pides al modelo que te señale los conflictos. Sirve cuando tienes que decidir y quieres oír también las objeciones que no se te ocurrirían. La síntesis final cuenta poco: te interesan las contrapartidas que conlleva cada decisión.

Úsala para:

- **Elegir un stack** para un proyecto nuevo (a «¿PHP+MySQL o Node+PostgreSQL?» cada especialista responde de forma distinta)
- **Evaluar una arquitectura** antes de escribir el código
- **Poner a prueba una idea** que te parece buena, para descubrir dónde se rompe antes de llegar a producción
- **Pedir una opinión** antes de una decisión con consecuencias (un refactor grande, una migración de base de datos, una biblioteca que entrará en muchos archivos)
- **Entender un tema** que conoces poco, escuchando varias voces

Este prompt es una plantilla que puedes reutilizar en el desarrollo de software:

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

Funciona por tres motivos:

- **Los puntos de vista son distintos.** El full stack ve el conjunto, PHP y JS el stack técnico, el DBA los datos, UX al usuario final, el PM los plazos y las prioridades.
- **Se piden los conflictos.** Sin «si hay observaciones discordantes, házmelo notar» el modelo tiende a inventarse un acuerdo. El desacuerdo es la parte más útil.
- **El código se explica paso a paso.** Así es más fácil descubrir las propuestas que parecen correctas y no lo son.

Veamos un caso. Tienes que crear un gestor de tareas interno para un equipo de 8 personas. Tienes tres caminos: una app PHP+MySQL, una app Next.js + PostgreSQL o una herramienta no-code. Lanzas el prompt anterior y continúas así:

```
Pregunta: para un gestor de tareas interno (equipo de 8 personas,
~500 tareas/mes, dashboard con filtros y una API REST para la
integración con Slack), evalúen tres opciones:
1. App PHP+MySQL a medida
2. Next.js + PostgreSQL a medida
3. Herramienta no-code (Airtable, Notion, ClickUp)

Quiero pros y contras de cada uno de ustedes, y una recomendación
final con las principales contrapartidas explicitadas.
```

Normalmente el full stack razona sobre el coste de mantenimiento a 3 años, mientras que PHP y JS comparan la experiencia de desarrollo. El DBA plantea el tema de las migraciones. UX recuerda que el no-code ya tiene una interfaz excelente, que tú nunca reharás igual de bien. El PM dice: «Para 8 personas no merece la pena escribir nada, usen Notion». Es la voz que por tu cuenta no habrías escuchado.

>
> **Merece la pena cuando**: decisiones de arquitectura o de stack con pros y contras reales, que no consigues sopesar por tu cuenta.
>
> **Es relleno cuando**: preguntas con una sola respuesta técnica («¿cuál es la complejidad de un quicksort?»). El debate alarga la respuesta y no añade nada.
>

#### 6.4.4 Context engineering: elegir qué entra en la ventana

Puedes formular bien la petición, pero el modelo solo sabe lo que le das. No puede revisar una arquitectura sin ver el código, ni escribir una ficha de producto sin las brand guidelines y las fichas existentes.

El **context engineering** es la elección de lo que pones a disposición del modelo antes de la pregunta: archivos, ejemplos, documentación, capturas de pantalla. Si el contexto es limpio y pertinente, también un prompt sencillo funciona bien.

El término se consolidó a mediados de 2025. Anthropic lo definió en el artículo [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) del 29 de septiembre de 2025. Es el conjunto de estrategias para elegir y mantener los mejores tokens durante la inferencia. Cuenta todo lo que entra en la ventana: instrucciones de sistema, herramientas, servidores MCP, datos externos, historial de mensajes. El artículo lo presenta como la evolución natural del prompt engineering. Cómo se sitúan las dos disciplinas entre las demás «ingenierías» de la IA es el tema de la [sección 1.7](01-claude-code.md#17-del-prompt-engineering-al-graph-engineering).

En el chat web significa subir PDF, adjuntar imágenes y usar los Projects para conservar briefs y archivos de referencia. En Claude Code pasa por tres mecanismos:

- **`CLAUDE.md`** (véase el capítulo 7): el contexto del proyecto, con stack, convenciones y reglas, que se carga en cada sesión.
- **Auto Memory** (véase el capítulo 7): lo que Claude aprende y anota por su cuenta, válido también en las sesiones siguientes.
- **Subagents** (véase el capítulo 12): si el material es mucho, lo lee un subagent y a ti te llega solo el resumen.

El artículo de Anthropic describe tres técnicas para las tareas largas y, aparte, el retrieval just in time. Las encuentras todas en Claude Code:

- **Compaction**: cerca del umbral de compactación, la conversación se resume y se continúa a partir del resumen. En Claude Code es `/compact`, más la compactación automática que la CLI ejecuta por su cuenta (sección 8.5).
- **Notas estructuradas**: el agente escribe apuntes fuera de la ventana y los relee cuando hacen falta. Es el principio de Auto Memory y de los archivos de progreso que puedes pedirle que lleve.
- **Arquitecturas de subagents**: agentes especializados trabajan en tareas acotadas, con una ventana limpia, y devuelven una síntesis (sección 8.6 y capítulo 12).
- **Retrieval just in time**: el agente conserva solo referencias ligeras, como rutas de archivos, consultas y enlaces, y carga los datos en el momento en que los necesita. Por ejemplo, usa `head` y `tail` para leer una parte de un archivo grande.

**Más contexto no es automáticamente mejor.** El artículo habla de «attention budget»: la atención del modelo es limitada y cada token de más consume un poco. Conviene, por tanto, buscar el conjunto más pequeño de tokens útiles para obtener el resultado. También la investigación de [Chroma sobre el context rot](https://www.trychroma.com/research/context-rot) muestra que el modelo empeora cuando el contexto crece. De ello habla el [capítulo 8](08-contexto.md#8-gestión-del-contexto).

>
> **Merece la pena cuando**: el resultado depende de material que el modelo no conoce, como la base de código, las brand guidelines, los esquemas de base de datos o las decisiones pasadas. Casi siempre rinde más que un prompt elaborado.
>
> **Es relleno cuando**: lo cargas todo, porque el [context rot](08-contexto.md#81-qué-es-el-contexto-y-por-qué-importa) empeora las respuestas. Elige los archivos pertinentes para la tarea, no toda la carpeta `vendor/` ni todo el archivo de correo.
>

#### 6.4.5 Meta-prompting (el prompt para el prompt)

Si la tarea es nueva o compleja y no sabes por dónde empezar, **pide al modelo que escriba el prompt**:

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

El modelo no escribe el prompt enseguida, porque le falta información. Antes te hace las preguntas, y a menudo son justo las que no habías pensado.

>
> **Merece la pena cuando**: tarea nueva o vaga, dominio que no conoces, brief de marketing que hay que traducir en una especificación técnica. También es útil para los prompts que vas a reutilizar, es decir, que promoverás a `CLAUDE.md` o a una skill.
>
> **Es relleno cuando**: ya sabes formular la petición. Para un refactor trivial tardas menos en escribirla tú, en 30 segundos.
>

#### Tabla resumen: qué técnica para qué problema

| Técnica | Problema que resuelve | Pista de que «es la adecuada» |
|---|---|---|
| **Anatomía 4+1** | Salida vaga, genérica, inutilizable | Solo tienes que ser más específico |
| **Delimitadores de tipo XML** | Prompt largo en el que el modelo confunde las secciones | Tienes 3+ bloques distintos en el prompt |
| **Chain of Thought** | Respuestas que se saltan los pasos intermedios | Decisión compleja, de varias fases; con el thinking activo, antes effort o `ultrathink` |
| **Few-Shot** | Salida que no respeta un estilo preciso | Tienes 2-5 ejemplos del estilo que quieres |
| **Panel of Experts** | Decisión importante con pros y contras poco claros | Quieres oír voces distintas, no una síntesis |
| **Context Engineering** | El modelo no conoce tu contexto | Tienes material de referencia que cargar |
| **Meta-prompting** | No sabes bien por dónde empezar | Tarea nueva, vaga, que hay que formalizar |

En 2026 rinden más las instrucciones explícitas, el contexto cuidado y los ejemplos, cuando el formato los requiere. Un CoT escrito en todas partes, un panel sobre preguntas cerradas o el meta-prompting en tareas triviales añaden tokens y a menudo empeoran el resultado.

### 6.5 Particularidades de Claude Code frente al chat

Frente al chat, en Claude Code cambian tres cosas:

- **Tool use**: el prompt puede activar acciones. «Busca todas las funciones que usan `mysql_query`» en el chat produce una sugerencia. En la CLI Claude busca de verdad en los archivos y te da la lista real.
- **Plan Mode** (véase el capítulo 5): separa la planificación de la ejecución. Para las tareas no triviales es la forma más segura de formular peticiones arriesgadas.
- **`CLAUDE.md` y skills**: los prompts que funcionan no se reescriben cada vez. Se convierten en instrucciones permanentes en `CLAUDE.md` (véase el capítulo 7) o en skills (véase el capítulo 10). Cómo elegir lo explica la sección 6.9.

### 6.6 Los modelos de la generación 5: qué quitar de los prompts y qué añadir

A partir de Opus 4.7 los modelos siguen las instrucciones al pie de la letra: hacen lo que escribes, no lo que querías decir. Lo mismo ocurre con las instrucciones antiguas. Una línea que habías puesto en el `CLAUDE.md` para corregir el defecto de otro modelo se sigue ejecutando hoy, y a veces empeora el resultado. Con un modelo nuevo, por tanto, se empieza quitando.

Anthropic publica una guía de prompting para cada modelo reciente. Las últimas son las de [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) y [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2). Cómo usarlas depende de cómo trabajes:

- **Si llamas a la API**, los textos listos de las guías son para ti. Los añades al system prompt de tu aplicación, pero solo si ves el defecto que corrigen.
- **Si usas Claude Code**, no hace falta copiarlos. Lo precisa la guía de Opus 5.6: Claude Code construye por sí mismo las peticiones y los prompts. A ti te sirve la descripción de los comportamientos, para escribir mejor cada petición, elegir el effort y limpiar el `CLAUDE.md`.

Los prompts que ya funcionan se conservan: las guías de Opus 5.6 y Sonnet 5.6 aconsejan cambiar solo lo que ves que sale mal. Los consejos para cada modelo están en las fichas del [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos). Aquí tienes seis puntos que conviene revisar con todos.

**Quita las verificaciones genéricas.** Opus 5 revisa su propio trabajo sin que se lo pidas. Fórmulas como «double-check your answer» o «use a subagent to verify» añaden una segunda revisión: gastas más tokens y la calidad sigue igual. [Su guía](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) dice que las quites, no que las reescribas. Conserva, en cambio, las comprobaciones que se pueden ejecutar, como «los tests deben pasar» o «`npm run build` debe terminar sin errores». Le dicen al modelo cuándo ha acabado. Con effort `low` hacen todavía más falta, porque ahí los modelos Sonnet recientes verifican menos su propio trabajo.

**Delimita el perímetro.** Opus 5 puede añadir pasos que no has pedido. Sonnet 5.5 añade con gusto tests y documentación, Sonnet 5.6 puede hacer otros cambios. Si el trabajo es acotado, escríbelo en la petición: «haz el cambio más pequeño que resuelva el problema y propón el resto». También cuenta de quién es el código. Si le dices a Fable 5.2 que el repositorio es suyo, elimina más duplicados, pero toca también partes que no has mencionado.

Para quien usa la API, la guía de Opus 5 propone este texto. En Claude Code puedes adaptar una de sus líneas en el `CLAUDE.md`, si el modelo amplía el trabajo en cada sesión:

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

**Pide la longitud que necesitas.** Opus 5 escribe respuestas y documentos más largos que los modelos anteriores. Opus 5.6 es más conciso que Opus 5.5 y en raras ocasiones deja fuera detalles útiles. El effort no lo resuelve: regula cuánto piensa el modelo, no cuánto escribe. Indica un límite de palabras, o bien pide «incluye todos los puntos, también los menores». Para los documentos la guía de Opus 5 sugiere:

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**En las revisiones, pide todo y filtra después.** Opus 5 encuentra muchos bugs reales. Pero si el prompt dice «señala solo los problemas graves», lo toma al pie de la letra y señala menos. Pide que te dé todos los problemas y fíltralos en un segundo paso, como en el caso 3 de la sección 6.7 con el campo `severity`.

**Regula el effort, no pidas que piense más o menos.** En Claude Code los modelos actuales parten de `medium` (sección 1.5). El mismo nombre no indica la misma cantidad de razonamiento en modelos distintos: cuando cambies de modelo, empieza de nuevo por el valor por defecto y prueba también `low`. El comando es `/effort` (capítulo 4).

Sube a `high` o `xhigh` cuando es fácil olvidar un caso límite, por ejemplo con un bug en código que no has escrito tú. Usa `max` solo para los problemas difíciles: en el trabajo normal cuesta más y a menudo no rinde más. Las frases como «responde sin razonar» no son fiables: en Fable 5.2 no detienen el thinking a partir de `medium`.

**Describe las actualizaciones que quieres recibir.** Opus 5 cuenta cada paso. En cambio, Opus 5.6, Sonnet 5.6 y Fable 5.2 pueden ponerse a trabajar sin decirte qué van a hacer. Si quieres saberlo, pídelo: «antes de empezar dime en una frase qué vas a hacer». Si quieres aprobar el plan antes de que toque los archivos, usa Plan Mode (capítulo 5).

Cuando cambies de modelo, relee el `CLAUDE.md` y las skills y busca tres cosas:

- fórmulas como «vuelve a comprobar», «verifica dos veces», «piensa con atención»;
- peticiones de señalar solo los problemas graves;
- prohibiciones absolutas nacidas de un caso particular. Fable 5.2 toma cada «nunca» al pie de la letra: escribe cuándo se aplica la regla y por qué.

Estas indicaciones proceden de las pruebas de Anthropic. Pruébalas en tu trabajo antes de adoptarlas.

### 6.7 Ejemplos de antes y después

Tres casos realistas de desarrollo, en versión vaga y en versión estructurada.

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
- Nada de bibliotecas externas nuevas.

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
Contexto: Vitest, módulo de validación de email en TypeScript (véase la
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

**Caso 3: salida estructurada para una pipeline**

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

La primera restricción pide todos los problemas, también los menores. Con «señala solo los problemas graves» el modelo señalaría menos. El campo `severity` permite al script filtrar después (véase la sección 6.6).

### 6.8 Antipatrones comunes

Estos son los errores más frecuentes:

- **Hope Coding**: «escríbeme una descripción de producto», «corrige este bug», «refactoriza esta función». Faltan contexto, restricciones y formato, así que el resultado es aleatorio.
- **Varias tareas en un prompt**: «refactoriza la función, escribe los tests, actualiza la documentación y haz commit». El modelo puede descuidar alguna y la calidad de cada una baja. Mejor una tarea cada vez.
- **Fiarse del rol como atajo**: «actúa como un senior engineer» completa un buen prompt, no lo sustituye.
- **Contexto demasiado largo o caótico**: 50 archivos cargados «por si acaso», 200 líneas de logs irrelevantes, un proyecto entero cuando bastaba una síntesis. El modelo empeora (capítulo 8).
- **Ambigüedad en las restricciones**: «no demasiado largo», «en un tono adecuado». Escribe restricciones medibles: «máximo 100 líneas», «tono cercano como en los ejemplos de abajo».
- **Instrucciones de verificación heredadas**: «vuelve a comprobar siempre la respuesta», «verifica dos veces antes de cerrar». Con los modelos que se revisan solos, únicamente aumentan el consumo (sección 6.6). Las comprobaciones ejecutables, como los tests que deben pasar, siguen siendo válidas.
- **No documentar los prompts que funcionan**: reescribirlos es tiempo perdido (véase 6.9).

### 6.9 Promover un prompt: cuándo pasa a CLAUDE.md o a una skill

Un prompt que funciona puede tener tres destinos:

- **Ninguno**: lo reescribes cuando hace falta. Va bien para las tareas ocasionales.
- **`CLAUDE.md`** (véase el capítulo 7): se carga en cada sesión. Es el lugar de las reglas que se aplican siempre en el proyecto, como convenciones de código, comandos de build y prohibiciones.
- **Skill** en `.claude/skills/` (véase el [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)): es el lugar de los workflows recurrentes, que invocas con un solo comando y no hacen falta en cada prompt.

Las reglas prácticas son dos. **Una corrección se guarda a la segunda**: cuesta una línea en `CLAUDE.md` y evita un error. **Un prompt de trabajo se convierte en skill a la tercera**, porque una skill hay que escribirla y mantenerla.

Los custom slash commands de `.claude/commands/` siguen funcionando, pero se han integrado en las skills. Para las diferencias y la migración, véase la [sección 15.6](15-workflows-avanzados.md#156-custom-slash-commands).

### 6.10 Prompt library: archivar y versionar

Los prompts que funcionan merecen archivarse. Bastan unas pocas costumbres:

- **Una carpeta** `prompts/` con un archivo por cada prompt: `code-review-php.md`, `refactor-typescript.md`, etc. También vale un único archivo Markdown o Notion.
- **Una ficha** por cada prompt: caso de uso, texto, problemas conocidos.
- **Las versiones**: cuando modifiques un prompt, conserva la versión anterior con un sufijo (`-v1.md`, `-v2.md`) y anota qué ha cambiado y por qué.
- **Los fallos**: cuando un prompt falle, anota el caso: te servirá para mejorarlo.

Los prompts que más usas en Claude Code puedes convertirlos en skills ([sección 6.9](#69-promover-un-prompt-cuándo-pasa-a-claudemd-o-a-una-skill)).

---

> ← [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) | [Índice](README.md) | [7. Memoria persistente: CLAUDE.md y Auto Memory](07-memoria.md) →
