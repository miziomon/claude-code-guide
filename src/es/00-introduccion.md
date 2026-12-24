# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Prefacio](00-prefacio.md) | [Índice](README.md) | [1. Qué es Claude Code](01-claude-code.md) →

---

## Introducción

*Una guía pensada para quien quiere empezar a usar Claude Code de forma profesional.*

Esta guía es una introducción práctica a **Claude Code**, la CLI agéntica de Anthropic. Lleva a Claude al terminal como colaborador operativo: lee el código, ejecuta comandos, modifica archivos y gestiona workflows completos.

Está escrita para desarrolladores que quieren trabajar en serio con la herramienta, sin depender del boca a boca ni de tutoriales sueltos. El recorrido va de la instalación a los workflows avanzados. Los ejemplos vienen de proyectos WordPress/PHP y Node/TypeScript.

### Por qué esta guía

En los últimos meses he visto pasar bastantes contenidos sobre Claude Code. Llegado un punto, distinguí dos categorías que se repetían.

La primera son los **videotutoriales** que te explican qué es la herramienta y se quedan ahí. Son útiles los primeros diez minutos; luego te das cuenta de que has visto un tráiler. Has visto lo que puede hacer en abstracto, pero todavía no sabes cómo usarla en un proyecto tuyo.

La segunda son las **guías a cambio de un email**. El post en redes sociales dice *«he preparado la guía definitiva, déjame un comentario y te la envío»*. Después vienen el mensaje privado, la landing page, el formulario y la newsletter, con su spam correspondiente. A veces el PDF del final está incluso bien hecho, pero lo pagas demasiado caro en atención y privacidad.

Así que pensé algo bastante obvio:

> *Uso cada día una herramienta que sirve exactamente para producir trabajos complejos en poco tiempo.*
> *¿Por qué no la uso para escribir la guía bien hecha que me habría gustado leer y que no he encontrado?*

Lo que tienes delante es el resultado, verificado con la documentación oficial de Anthropic y con el changelog de Claude Code. No hay flags inventados ni skills pescadas en hilos de Reddit sin comprobar. No tienes que escribir mensajes, dejar un email ni suscribirte a una newsletter. Es un PDF con licencia **Creative Commons BY-SA 4.0**: lo descargas, lo lees, lo imprimes y se lo pasas a tus colegas si te resulta útil.

Las observaciones de los lectores forman parte del trabajo. Encontrarás los contactos en la sección [Comentarios y fe de erratas](#comentarios-y-fe-de-erratas). El código QR de la portada lleva a la página oficial de la guía.

### A quién va dirigida

- Desarrolladores web (PHP, JavaScript, Python) familiarizados con el terminal y con Git
- Profesionales que quieren incorporar la IA a su trabajo diario de forma consciente
- Equipos técnicos que están evaluando herramientas de IA agénticas para el desarrollo
- Participantes en los talleres de Mavida sobre *vibe coding* (desarrollo guiado por prompts estructurados en lugar de escribir el código a mano) y desarrollo asistido por IA

### Qué encontrarás

- **Capítulos 1-6, las bases**: qué hace Claude Code, instalación, primer proyecto, comandos esenciales, Plan Mode y prompt engineering. El capítulo 1 cuenta también cómo se ha pasado del prompt al contexto, al harness y al loop.
- **Capítulos 7-14, los mecanismos**: memoria persistente con `CLAUDE.md`, gestión del contexto, seguridad, skills, MCP, subagents, hooks y plugins.
- **Capítulo 15**: workflows prácticos, superficies distintas del terminal y tareas programadas.
- **Capítulo 16**: Claude Code comparado con los demás harness de programación.
- **Capítulo 17**: cuándo conviene la CLI y cuándo es mejor quedarse en el chat.

### Qué no encontrarás

Esta no es una referencia completa: para eso está la documentación oficial, enlazada en el Anexo B. El objetivo es que en uno o dos días trabajes de forma productiva y sepas dónde profundizar cuando haga falta. Tampoco encontrarás promesas sobre las capacidades de la IA. Los riesgos reales se explican uno por uno: seguridad, prompt injection, costes ocultos de los tokens.

### Cómo leerla

Si estás empezando, lee en orden al menos hasta el capítulo 7. Si ya tienes instalado Claude Code y buscas buenas prácticas concretas, empieza por el índice. Al final encontrarás cuatro anexos:

- **Anexo A**: glosario de los términos recurrentes;
- **Anexo B**: fuentes para verificar y profundizar;
- **Anexo C**: notas de la versión de la CLI, con las novedades que afectan a los temas de la guía;
- **Anexo D**: cronología de los modelos Claude, con la ficha de cada uno.

### Cómo se ha escrito esta guía

Esta guía sobre Claude Code se ha escrito con Claude Code. Nació en italiano. Las ediciones inglesa, francesa y española son traducciones del original, alineadas sección por sección.

El texto fuente está en Markdown, dividido en archivos más pequeños reunidos en `src/capitoli/`, uno por sección. Al final del trabajo, los archivos se recomponen en `claude-code-guide-it.md`. Una pipeline en Python, basada en **Pandoc** y **WeasyPrint**, lo genera todo con el comando `python scripts/build_pdf.py`. Salen dieciséis PDF, cuatro por idioma: el formato A4 para imprimir en la oficina, el de 17×24 cm para el libro y la portada, clara y oscura.

Cada capítulo se ha discutido, escrito y afinado en sesiones de Claude Code. El modelo releía el documento entero para mantener la coherencia entre capítulos, comprobaba las referencias cruzadas y actualizaba el `CHANGELOG.md` en cada release. Para las decisiones editoriales que había que discutir, como un título o la posición de una sección, usaba Plan Mode antes de tocar el archivo. Las versiones siguen una semántica parecida a SemVer: minor para capítulos o secciones nuevos, patch para las correcciones.

La parte humana sigue ahí, entera: la idea inicial, los recortes, la voz, la revisión final, las decisiones de tono. Claude Code ha quitado el esfuerzo mecánico de mantener alineados contenido, estructura, referencias y build. A mí me ha quedado más tiempo para escribir bien.

### Comentarios y fe de erratas

Claude Code cambia deprisa, y algún error puede haber escapado a las comprobaciones. **Si encuentras una errata, un ejemplo que no funciona, un procedimiento obsoleto o un tema que convendría ampliar, avísame.** Las observaciones se incorporan a las versiones siguientes, y las notas de la versión citan a quien las ha enviado.

Escribe a **[maurizio@mavida.com](mailto:maurizio@mavida.com)** e indica, si puedes, el capítulo y la sección. Las actualizaciones, la fe de erratas y las nuevas versiones están en **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)**, adonde también llegas con el código QR de la portada. Cualquier observación es bienvenida, por pequeña que sea.

---

> ← [Prefacio](00-prefacio.md) | [Índice](README.md) | [1. Qué es Claude Code](01-claude-code.md) →
