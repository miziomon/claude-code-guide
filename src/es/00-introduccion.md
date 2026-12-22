# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Prefacio](00-prefacio.md) | [Índice](README.md) | [1. Qué es Claude Code](01-claude-code.md) →

---

## Introducción

*Una guía pensada para quien quiere empezar a usar Claude Code de forma profesional.*

Esta guía es una introducción práctica a **Claude Code**, la CLI agéntica de Anthropic que lleva el modelo Claude directamente al terminal como colaborador operativo, capaz de leer código, ejecutar comandos, modificar archivos y gestionar workflows completos.

El documento está pensado para **desarrolladores que quieren empezar a usar Claude Code de forma profesional**, sin depender del boca a boca ni de tutoriales fragmentados. Aquí encontrarás el recorrido completo desde la instalación hasta los workflows avanzados, con ejemplos concretos tomados de escenarios WordPress/PHP y de proyectos genéricos Node/TypeScript.

### Por qué esta guía

En los últimos meses me han pasado por delante bastantes contenidos sobre Claude Code, y llegado un punto distinguí dos categorías que se repetían.

La primera son los **videotutoriales** que te explican qué es la herramienta y se quedan ahí. Son útiles los primeros diez minutos, pero luego te das cuenta de que has visto un tráiler: has visto lo que Claude Code puede hacer en abstracto, pero todavía no sabes cómo usarlo de verdad en un proyecto tuyo.

La segunda son las **guías a cambio de un email**: el post en redes sociales *«he preparado la guía definitiva, déjame un comentario y te la envío»*, el clásico funnel comentario → DM → landing page → formulario → newsletter (con el spam correspondiente). A veces el PDF al final del funnel está incluso bien hecho, pero el precio que se paga en atención y privacidad es desproporcionado respecto al valor.

En un momento dado me detuve y pensé algo bastante obvio:

> *Uso cada día una herramienta que sirve exactamente para producir trabajos complejos en poco tiempo.*
> *¿Por qué no la uso para escribir la guía bien hecha que me habría gustado leer y que no he encontrado?*

Lo que tienes delante es el resultado, verificado por completo con la documentación oficial de Anthropic: cero flags inventados, cero skills fantasiosas pescadas en hilos de Reddit sin comprobar. Ningún DM que escribir, ningún email que dejar, ninguna newsletter a la que suscribirte para recibirla. Es un PDF publicado bajo licencia **Creative Commons BY-SA 4.0**: lo descargas, lo lees, lo imprimes, se lo pasas a tus colegas si te resulta útil.

Precisamente porque es un documento abierto y vivo, las observaciones de los lectores forman parte del proceso: encontrarás los contactos para la fe de erratas y las sugerencias en la sección [Comentarios y fe de erratas](#comentarios-y-fe-de-erratas), más abajo, o puedes escanear el código QR de la portada para llegar a la página oficial de la guía.

### A quién va dirigida

- Desarrolladores web (PHP, JavaScript, Python) familiarizados con el terminal y con Git
- Profesionales que quieren integrar la IA en su workflow diario de forma consciente
- Equipos técnicos que están evaluando la adopción de herramientas de IA agénticas en sus procesos de desarrollo
- Participantes en los talleres de Mavida sobre *vibe coding* (desarrollo guiado por prompts estructurados en lugar de la escritura manual del código) y desarrollo asistido por IA

### Qué encontrarás

Los primeros seis capítulos cubren las bases: qué hace Claude Code y cómo ha evolucionado la forma de trabajar con los modelos (del prompt al contexto, hasta el harness y el loop), cómo instalarlo, cómo estructurar el primer proyecto, los comandos esenciales, el Plan Mode y los principios de prompt engineering. Los capítulos 7-14 profundizan en los mecanismos que marcan la diferencia entre un uso casual y uno profesional: memoria persistente con `CLAUDE.md`, gestión del contexto, seguridad (sandbox y managed settings incluidos), skills, MCP, subagents, hooks y plugins. El capítulo 15 reúne workflows prácticos y consejos avanzados, incluidas las superficies distintas del terminal y las tareas programadas; el capítulo 16 compara Claude Code con los demás harness de coding, mientras que el capítulo 17 cierra con una reflexión honesta sobre cuándo la CLI supera al chat y cuándo, en cambio, es mejor quedarse en el navegador.

### Qué no encontrarás

Esta no es una referencia exhaustiva: para eso está la documentación oficial (enlazada en el Anexo B). El objetivo es poner al lector en condiciones de trabajar de forma productiva en uno o dos días, sabiendo dónde profundizar cuando haga falta. Tampoco encontrarás hype sobre las capacidades de la IA: el tono es técnico, honesto sobre los límites y atento a los riesgos reales (seguridad, prompt injection, costes ocultos de los tokens).

### Cómo leerla

Si estás empezando, lee en orden al menos hasta el capítulo 7 (CLAUDE.md). Si en cambio ya tienes instalado Claude Code y buscas buenas prácticas concretas, usa el índice como referencia temática. Al final encontrarás un glosario de los términos recurrentes (Anexo A), las fuentes oficiales para verificar y profundizar (Anexo B), las notas de la versión de la CLI con las novedades que afectan a los temas de la guía (Anexo C) y la cronología de los modelos Claude con la ficha de cada uno (Anexo D).

### Cómo se ha escrito esta guía

Esta guía es metacircular: se ha escrito usando el propio Claude Code. Nació en italiano; la edición inglesa es una traducción del original, alineada sección por sección. El texto fuente está en Markdown: se escribe en archivos más pequeños, uno por sección, reunidos en `src/capitoli/`, que al final del trabajo se recomponen en el archivo canónico `claude-code-guide-it.md`. Una pipeline de build en Python, basada en **Pandoc** y **WeasyPrint**, lo convierte con un único comando `python scripts/build_pdf.py` en ocho PDF, cuatro para la edición italiana y cuatro para la inglesa: el formato A4 para la impresión de oficina, el formato de 17×24 cm para la versión en libro y la portada del libro, en variante clara y oscura.

Cada capítulo se ha discutido, escrito y afinado en sesiones de Claude Code, mientras el modelo releía el documento entero para mantener la coherencia entre capítulos, comprobaba las referencias cruzadas y actualizaba el `CHANGELOG.md` en cada release. Cuando una decisión editorial requería discusión (el título, la posición de una sección, el tono de un pasaje), usaba el Plan Mode para ponernos de acuerdo antes de tocar el archivo. El versionado ha seguido una semántica parecida a SemVer (incrementos minor para capítulos o secciones nuevos, patch para correcciones editoriales), registrado al detalle en el `CHANGELOG.md` del repositorio.

La parte humana sigue ahí, entera: la idea inicial, los recortes editoriales, la voz, la revisión final, las decisiones de tono. Lo que Claude Code ha quitado es el esfuerzo mecánico de mantener sincronizado un documento en evolución en varias dimensiones (contenido, estructura, referencias cruzadas, build), dejándome más tiempo para lo que importa, es decir, escribir bien. Es exactamente el tipo de workflow que esta guía describe en el resto de las páginas.

### Comentarios y fe de erratas

Esta guía es un documento vivo: a pesar del cuidado puesto en la verificación, siempre son posibles errores, imprecisiones u omisiones, entre otras cosas porque el propio Claude Code evoluciona con rapidez. **Si encuentras una errata, un ejemplo que no funciona, un procedimiento ya obsoleto o un tema que merecería más profundidad, indícalo.** Las observaciones se recogerán e integrarán en las próximas versiones, y las notas de la versión citarán a quienes hayan contribuido.

Puedes enviar tus comentarios escribiendo a **[maurizio@mavida.com](mailto:maurizio@mavida.com)**, indicando, cuando sea posible, el capítulo y la sección de referencia. La página oficial de la guía, que recoge las actualizaciones, la fe de erratas y las versiones posteriores, está en **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)** y también se llega a ella con el código QR de la portada. Cualquier observación, incluso mínima, es bienvenida y contribuye a mejorar el trabajo para quien lea la guía después de ti.

---

> ← [Prefacio](00-prefacio.md) | [Índice](README.md) | [1. Qué es Claude Code](01-claude-code.md) →
