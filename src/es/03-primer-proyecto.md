# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Instalación y configuración](02-instalacion.md) | [Índice](README.md) | [4. Comandos y atajos esenciales](04-comandos.md) →

---

## 3. El primer proyecto de principio a fin

Veamos un flujo completo, con un plugin de WordPress que hay que analizar.

### 3.1 Paso 1: sitúate en el directorio del proyecto

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code usa **siempre** el directorio actual como contexto de trabajo. Para trabajar en un proyecto concreto no lances `claude` desde la home.

### 3.2 Paso 2: inicializa el proyecto

```bash
claude
```

Una vez dentro de la sesión interactiva, ejecuta:

```
/init
```

El comando analiza la estructura del proyecto y genera en la raíz un archivo `CLAUDE.md`, o propone mejoras si ya existe. El archivo contiene:

- Visión general del proyecto (stack tecnológico detectado)
- Arquitectura principal
- Comandos de build/test detectados (de `package.json`, `composer.json`, etc.)
- Convenciones del código

Hay además dos variantes:

- Con la variable de entorno `CLAUDE_CODE_NEW_INIT=1`, `/init` te pregunta primero qué archivos generar, entre `CLAUDE.md`, skills y hooks.
- Si vienes de OpenAI Codex, Gemini CLI o Cursor, `/import` trae a Claude Code los archivos de instrucciones, los servidores MCP, los comandos, los subagents y las skills presentes en la máquina. Con `--dry-run` muestra qué importaría sin escribir nada. Para Codex y Gemini CLI te lo propone el propio `/init`.

### 3.3 Paso 3: revisa y personaliza CLAUDE.md

El archivo generado es un punto de partida. Ábrelo y comprueba tres cosas:

- Los **comandos** (build, test, lint) son los que usas y funcionan si se lanzan desde la raíz.
- Las **convenciones** son las que quieres, no el reflejo de las incoherencias del código.
- Están las **reglas no escritas**, las que solo conoces tú y que Claude no puede deducir de ningún archivo: «nada de jQuery», «los tests se ejecutan sobre la base de datos real».

Para releerlo sin salir de la sesión usa `/memory`, que abre los archivos `CLAUDE.md`, o pide a Claude que te lo muestre. El [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory) explica qué poner en el archivo, con ejemplos completos.

### 3.4 Paso 4: primera petición

> **Atención al modo de arranque**: desde la v2.1.284 las sesiones interactivas arrancan en auto mode en todos los planes. Por tanto, Claude modifica casi todos los archivos y ejecuta casi todos los comandos sin preguntar. Escribir «No modifiques nada» es una instrucción, no un bloqueo.

Antes de escribir el prompt elige el modo:

- **Solo lectura**: pulsa `Shift+Tab` hasta ver `plan mode on`. Si no aparece, sal y vuelve a arrancar con `claude --permission-mode plan`. En Plan Mode las modificaciones de archivos quedan bloqueadas hasta que apruebas un plan, pero un comando de shell todavía puede cambiar alguno ([capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)).
- **Confirmación en cada acción**: es el modo Manual. Desde el auto mode llegas con el primer `Shift+Tab`, o arranca con `claude --permission-mode manual`.
- **Auto mode**: no tienes que hacer nada. Cómo funciona se explica en la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

Para esta exploración usa Plan Mode y escribe:

```
Analiza la estructura del plugin y explícame:
1. Cómo está organizado el código (namespaces, patrones)
2. Cómo se registra el bloque de Gutenberg
3. Dónde se gestionan los controles de acceso
No modifiques nada, solo explora e informa.
```

Claude lee los archivos relevantes, escribe el análisis y se detiene a la espera de nuevas instrucciones.

### 3.5 Paso 5: sal de la sesión

```
/exit
```

También puedes usar `/quit`, que es un alias, o pulsar `Ctrl+D` dos veces (la primera solo muestra una sugerencia de confirmación). Si estás conectado a una sesión en segundo plano, `/exit` se limita a desconectarte y la sesión sigue trabajando.

Salir no borra nada: la conversación queda guardada en la máquina y puedes retomarla donde la dejaste. Cierra la sesión sin reparos cuando hayas terminado un bloque de trabajo, en vez de dejarla abierta durante días acumulando contexto.

### 3.6 Paso 6: retoma donde lo dejaste

Cuando vuelvas al proyecto:

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

El flag `--continue` (forma corta `-c`) carga la sesión más reciente de este directorio. Para retomar otra:

- `claude --resume` (o `-r`) muestra una lista de sesiones pasadas entre las que elegir. Acepta también el ID o el nombre de una sesión (`claude --resume auth-refactor`).
- El nombre se asigna con `--name` al arrancar o con `/rename` durante el trabajo.
- Dentro de una sesión ya abierta usa `/resume [sesión]`.
- En la lista aparecen también, marcadas con `bg`, las sesiones en segundo plano. Desde la v2.1.285, si retomas una que todavía se está ejecutando, se abre directamente en este terminal.

---

> ← [2. Instalación y configuración](02-instalacion.md) | [Índice](README.md) | [4. Comandos y atajos esenciales](04-comandos.md) →
