# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Anexo C — Notas de la versión](anexo-c-notas-de-version.md) | [Índice](README.md) | [Sobre el autor](sobre-el-autor.md) →

---

## Anexo D — Cronología de los modelos

De noviembre de 2025 a diciembre de 2026 Anthropic ha publicado un modelo nuevo casi cada mes. Aquí encontrarás qué ha cambiado con cada lanzamiento y qué efecto ha tenido en Claude Code. Los modelos superados tienen pocas líneas; los que se usan hoy, una ficha completa.

Los datos están actualizados a 22 de diciembre de 2026 y vienen de las fuentes oficiales enumeradas en el [Anexo B](anexo-b-fuentes.md#anexo-b--fuentes). Los precios están en dólares por millón de tokens, entrada y salida. La tabla con todos los precios y los alias está en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude).

<figure class="timeline">
<img src="../assets/timeline-modelli.svg" alt="Línea temporal de los modelos Claude de noviembre de 2025 a diciembre de 2026, dividida en cuatro filas: Fable, Opus, Sonnet y Haiku">
<figcaption>Los lanzamientos de Opus 4.5 a Sonnet 5.6. Los círculos rellenos son los modelos que hoy responden a los alias <code>fable</code>, <code>opus</code>, <code>sonnet</code> y <code>haiku</code>.</figcaption>
</figure>

### La generación 4 (noviembre de 2025 - mayo de 2026)

**Opus 4.5** (24 de noviembre de 2025, 5/25). El precio de Opus baja a un tercio y nace el parámetro effort. Está obsoleto: se retirará el 22 de enero de 2027.

**Opus 4.6** (5 de febrero de 2026, 5/25). Es el primer Opus con la ventana de un millón de tokens. En Claude Code debuta con los Agent Teams (v2.1.32).

**Sonnet 4.6** (17 de febrero de 2026, 3/15). Lleva la ventana de un millón a la gama media (v2.1.45). En Claude Code este modelo y Opus 4.6 solo la usan con el sufijo `[1m]`.

**Opus 4.7** (16 de abril de 2026, 5/25). Sigue las instrucciones al pie de la letra, y los prompts hay que escribirlos en consecuencia (capítulo 6). Introduce el effort `xhigh` (v2.1.111) y un tokenizer nuevo. El mismo texto produce alrededor de un 30% más de tokens.

**Opus 4.8** (28 de mayo de 2026, 5/25). Cuando no está seguro lo dice, en lugar de inventar. Llega con los workflows dinámicos (v2.1.154). Hoy recibe las peticiones de ciberseguridad bloqueadas en Fable y Opus.

### La generación 5 (junio - julio de 2026)

**Fable 5 y Mythos 5** (9 de junio de 2026, 10/50). Inauguran una clase por encima de Opus, pensada para el trabajo autónomo muy largo (v2.1.170). Son el mismo modelo. Fable tiene además unos filtros de seguridad y está abierto a todos; Mythos está reservado a las organizaciones aprobadas.

**Sonnet 5** (30 de junio de 2026, 2/10). Cuesta menos que Sonnet 4.6 y revisa por sí solo su propio trabajo (v2.1.197). Sigue siendo el classifier por defecto del auto mode.

**Opus 5** (24 de julio de 2026, 5/25). Verifica sin que se lo pidas y delega con facilidad en los subagents (v2.1.219). Por eso las instrucciones «vuelve a comprobarlo todo» de los antiguos `CLAUDE.md` solo hacen gastar tokens.

### El otoño de 2026: costes más bajos

**Fable 5.1 y Mythos 5.1** (1 de septiembre de 2026, 10/50). La lista de precios no cambia, pero releer la caché cuesta un 75% menos. Según Anthropic, una sesión típica cuesta alrededor de una cuarta parte menos (v2.1.257).

**Opus 5.5** (22 de septiembre de 2026, 4/20). Es el primer Opus de la generación 5 que baja de precio y se convierte en el modelo por defecto de todos los planes de pago (v2.1.280). El thinking está siempre activo y el effort parte de `medium`. Sigue siendo el modelo por defecto del plan Enterprise.

**Sonnet 5.5** (28 de septiembre de 2026, 2/10). Tiene los mismos precios que Sonnet 5, pero usa menos tokens y responde más deprisa (v2.1.284). Releer la caché cuesta la mitad.

**Haiku 5.5** (7 de octubre de 2026, 0,10/0,50). Sigue siendo el modelo detrás del alias `haiku` en la API de Anthropic (v2.1.293). Lleva a la gama económica la ventana de un millón de tokens y el thinking adaptativo. Atención al precio: por encima de los 100.000 tokens de prompt sube a 0,50/2,50. Úsalo para los trabajos repetitivos y para los subagents de exploración.

### Fable 5.2 y Mythos 5.2 (9 de noviembre de 2026)

Fable 5.2 cuesta **8/40**, un 20% menos que Fable 5.1, y escribe hasta un 30% más rápido. Releer la caché cuesta 0,20 dólares. Por primera vez la clase Fable tiene un fast mode, que cuesta el doble y en las suscripciones consume solo créditos de uso. Mythos 5.2 es el mismo modelo, reservado a las organizaciones verificadas.

En los datos del anuncio el salto más claro está en el trabajo técnico largo. En FrontierCode 2.0 pasa del 32,4% al 49,1%.

En Claude Code es el modelo del alias `fable` desde la v2.1.321. Parte de effort `medium`, mientras que en la API el valor por defecto es `high`. Ningún plan lo usa como modelo de partida, así que tienes que elegirlo tú con `/model fable`.

La guía oficial de prompts da tres consejos útiles también en la CLI:

- **Poda el `CLAUDE.md`.** Fable 5.2 sigue al pie de la letra cada antigua cautela. En lugar de «nunca» escribe cuándo vale la regla y por qué.
- **Di qué queda por hacer.** Con effort bajo puede detenerse antes del final, y «continúa» es demasiado vago.
- **Vigila las delegaciones.** Recurre con facilidad a los subagents, que pueden pesar mucho en la factura.

Úsalo para migraciones enormes y problemas abiertos, después de haber probado Opus 5.6.

### Opus 5.6 (21 de diciembre de 2026)

Opus 5.6 cuesta **4/20**, como Opus 5.5, y lo sustituye como punto de partida. Desde la v2.1.354 es el modelo por defecto de los planes Pro, Max, Ultra y Team y de la API. En el plan Enterprise el modelo por defecto sigue siendo Opus 5.5, y los modelos 5.6 solo se pueden elegir después de que un administrador los haya habilitado.

La mejora se nota sobre todo con effort `medium`, que es el valor por defecto. En FrontierCode 2.0, a ese nivel, pasa del 31% de Opus 5.5 al 56%, con un coste por ejecución más bajo. En la tabla del anuncio también está por delante de Fable 5.2 en casi todas las pruebas, a mitad de precio. Son números de Anthropic: antes de cambiar de costumbres haz una prueba con tu código.

Cuando pases desde Opus 5.5, comprueba cuatro cosas:

- **Effort.** El nivel que habías guardado no se hereda. Vuelve a partir de `medium` y prueba también `low`.
- **Prompts.** Los escritos para Opus 5.5 valen tal cual. Corrige solo lo que veas salir mal.
- **Fast mode.** Por ahora funciona solo en Google Cloud. En las demás plataformas, para ir rápido, quédate en Opus 5.5.
- **Conservación de los datos.** Anthropic conserva los datos durante 30 días, salvo acuerdos específicos. Opus 5.5 no tenía esta condición: si trabajas para clientes con reglas estrictas, compruébalo antes.

Para volver atrás basta `/model claude-opus-5-5`.

### Sonnet 5.6 (21 de diciembre de 2026)

Sonnet 5.6 cuesta **2/10**, como Sonnet 5.5. Es el modelo del alias `sonnet` desde la v2.1.354 y el que ejecuta los planes de `opusplan`. En FrontierCode 2.0, con el effort más alto, sube del 42,2% al 52,1%. En Terminal-Bench 4.1, en cambio, baja un poco, del 68,8% al 67,9%.

Los precios son los mismos; la factura, no. Con la configuración de Claude Code cuesta alrededor de un 10% más que Sonnet 5.5, porque carga más herramientas en el contexto. Si el coste importa, prueba el effort `low`: según Anthropic cuesta menos que con `medium` y a menudo da mejores resultados que Sonnet 5.5.

También aquí, tres consejos de la guía de prompts:

- **Delimita el trabajo.** Puede hacer modificaciones que no has pedido. Escribe «haz la modificación más pequeña que resuelva el problema».
- **Pide un informe completo.** Al final puede callarse algún detalle. Haz que enumere modificaciones, errores y cosas sin verificar.
- **Protege las rutas de los archivos.** Cuando compacta la conversación puede perderlas. Da a `/compact` la instrucción de conservarlas.

Úsalo para ejecutar un plan ya escrito y para los subagents de dificultad media.

### Cuando un filtro bloquea la petición

Los modelos recientes tienen filtros de seguridad en cuatro ámbitos. Si un filtro se activa, Claude Code repite la petición en otro modelo. Puede ocurrir también con código inocuo, por ejemplo en una prueba de seguridad de tu propio sitio.

| Modelo | Ciberseguridad | Biología | Criptoanálisis | Investigación en LLM |
|----------|----------|----------|----------|----------|
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |

Haiku 5.5 no tiene sustituto: la petición termina con un rechazo. El cambio para el criptoanálisis requiere la v2.1.345. Para desactivar el cambio automático abre `/config` y en la opción «Switch models when a message is flagged» elige «Ask each time».

---

<section class="interior-blank"></section>

---

> ← [Anexo C — Notas de la versión](anexo-c-notas-de-version.md) | [Índice](README.md) | [Sobre el autor](sobre-el-autor.md) →
