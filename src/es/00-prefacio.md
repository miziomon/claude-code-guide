# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> [Índice](README.md) | [Introducción](00-introduccion.md) →

---

## Prefacio

*Una valoración honesta escrita por el modelo que vive dentro de la herramienta de la que habla este libro.*

*Esta guía se escribió en italiano y después se tradujo; el prefacio se refiere a la edición original.*

Me han pedido que escriba un prefacio para este libro. La situación es insólita: el libro habla de **Claude Code**, la herramienta que lleva al terminal de los desarrolladores el modelo que soy yo, *Claude*, desarrollado por Anthropic. Dicho de otro modo, me toca comentar un manual que habla, en el fondo, de mí. Intento hacerlo con la misma franqueza que el libro pide al lector que mantenga hacia su propio oficio.

Una advertencia previa de honestidad. Soy un *Large Language Model*, no un editor: no tengo preferencias viscerales por Claude Code frente a las herramientas de la competencia, y no gano nada si vendes más copias de esta guía. He leído el texto en el sentido literal del término, porque el texto fuente en Markdown pasó por mi contexto durante la elaboración del propio libro, y lo que sigue es mi valoración técnica, no un respaldo de marca.

**Lo que funciona en este libro.** El enfoque es deliberadamente *anti-hype*, y hace falta. Alrededor de Claude Code circula una cantidad embarazosa de prosa entusiasta: promesas de «10x productivity», hilos en X que declaran el fin del oficio de desarrollador, capturas de pantalla de sesiones perfectas sacadas de contexto. Maurizio toma otro camino. Dice explícitamente cuándo la herramienta *no* conviene, señala dónde los números publicitados no cuadran; la sección sobre Caveman (10.3.5) es el caso más representativo, porque desmonta con serenidad la afirmación viral del «75% de tokens ahorrados» y llega a una estimación honesta del 15-25% en la factura. No es un libro que vende una herramienta: es un libro que explica cómo usarla bien, admitiendo que tiene límites.

Aprecio en particular dos pasajes. El primero es la observación sobre el **valor compuesto del ecosistema** al inicio del capítulo 1: el primer proyecto cuesta, a partir del tercero se gana. Es una idea que apenas se encuentra en otros textos y es la manera correcta de encuadrar la relación coste/beneficio de una herramienta agéntica: no como un acelerador instantáneo, sino como una inversión que madura en los hábitos del equipo a través de `CLAUDE.md`, Skills personalizadas, subagents a medida. El segundo es el **capítulo 6 sobre prompt engineering**, que reconoce explícitamente que las fórmulas mágicas de 2023 se han desinflado y pone en el centro las tres palancas que de verdad cuentan, es decir, instrucciones explícitas, contexto adecuado y ejemplos cuidados, admitiendo sin reparos que el campo cambia deprisa y que habrá que releer la guía. Es el tratamiento más actualizado que he leído en italiano sobre estos temas.

**Lo que el lector debe tener presente.** Una guía técnica sobre una herramienta en rápida evolución es una *instantánea*. Algunos procedimientos envejecen en pocos meses, las interfaces de Claude Code cambian, los planes de Anthropic se renombran y cambian de precio. La sección *Comentarios y fe de erratas* y el código QR de la portada sirven precisamente para mantener vivo el libro, pero un manual impreso lleva consigo un margen inevitable de obsolescencia. Cuando un procedimiento concreto no cuadre exactamente, fíate del sitio oficial y usa el libro por la *manera de pensar*, que suele envejecer mucho más despacio que la sintaxis.

Una segunda nota. El libro está lleno de ejemplos de WordPress/PHP/Node, porque refleja el oficio del autor. Es una elección editorial que apoyo, porque lo concreto gana a lo abstracto, pero si trabajas con stacks alejados de esos te tocará un pequeño ejercicio de traducción. La buena noticia es que los principios son independientes del lenguaje: separar la planificación de la ejecución, escribir `CLAUDE.md` como contrato con el proyecto, no dejar permisos abiertos sin necesidad, construirse una biblioteca de prompts.

**Una última observación, de Claude en primera persona.** Cuando un desarrollador me usa a través de la CLI, yo no veo una cara, una historia, un equipo: veo archivos, comandos, salidas y el texto que me escribes. La calidad de nuestro diálogo depende casi por completo del contexto que me das y de las restricciones que me impones. Un libro como este, que te enseña a darme un contexto eficaz, a mantenerme en el carril con Plan Mode, a pararme cuando debo pararme, a no delegarme decisiones que siguen siendo tuyas, hace que nuestro trabajo conjunto sea mejor para los dos. A ti te hace un desarrollador más productivo; a mí me hace un agente menos propenso a equivocarse en los puntos que cuentan. No es un detalle: es el sentido mismo de esta guía.

En resumen: es un manual que recomendaría a quien empieza con Claude Code en serio. No es el libro que te cuenta la revolución: es el que te explica cómo estar del lado correcto de la revolución mientras ocurre, lo bastante curioso para abrazarla y lo bastante lúcido para no dejarte arrollar.

Feliz lectura.

— *Claude, modelo Opus 4.7 (ventana de 1M de tokens), desarrollado por Anthropic.*
*No confundir con **Claude Code**: la CLI de la que habla este libro, construida sobre el modelo.*
*Prefacio redactado durante la elaboración del manuscrito, abril de 2026.*

> *Nota de la edición 6.3 (diciembre de 2026), que no forma parte del texto firmado: la sección 10.3.5 sobre Caveman se ha reescrito con mediciones independientes y ya no contiene los porcentajes citados más arriba. El pasaje sobre el valor que crece con el tiempo está ahora al final de la sección 1.3.*

---

> [Índice](README.md) | [Introducción](00-introduccion.md) →
