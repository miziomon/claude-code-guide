# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Instalación y configuración](02-instalacion.md) | [Índice](README.md) | [4. Comandos y atajos esenciales](04-comandos.md) →

---

## 3. El primer proyecto de principio a fin

Un flujo completo desde cero, tomando como ejemplo un plugin de WordPress que hay que analizar.

### 3.1 Paso 1: sitúate en el directorio del proyecto

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code usa **siempre** el directorio actual como contexto de trabajo. No lances `claude` desde la home si quieres trabajar en un proyecto concreto.

### 3.2 Paso 2: inicializa el proyecto

```bash
claude
```

Una vez dentro de la sesión interactiva, ejecuta:

```
/init
```

Este comando analiza la estructura del proyecto y genera automáticamente un archivo `CLAUDE.md` en la raíz. El archivo contiene:

- Visión general del proyecto (stack tecnológico detectado)
- Arquitectura principal
- Comandos de build/test detectados (de `package.json`, `composer.json`, etc.)
- Convenciones del código

Dos variantes útiles. Si defines la variable de entorno `CLAUDE_CODE_NEW_INIT=1`, `/init` se convierte en un recorrido interactivo que, antes de explorar el código, pregunta qué archivos generar, entre `CLAUDE.md`, skills y hooks. Si en cambio vienes de otro agente, `/import` trae a Claude Code la configuración de OpenAI Codex, Gemini CLI o Cursor presente en la máquina: archivos de instrucciones, servidores MCP, comandos, subagents y skills; con `--dry-run` muestra qué importaría sin escribir nada. El propio `/init`, cuando encuentra una configuración de Codex o Gemini CLI, propone importarla.

### 3.3 Paso 3: revisa y personaliza CLAUDE.md

El archivo generado automáticamente es un punto de partida, no un producto terminado. Ábrelo y comprueba tres cosas en particular: que los **comandos** detectados (build, test, lint) sean de verdad los que usas y funcionen si se lanzan desde la raíz; que las **convenciones** deducidas del código existente sean las que quieres y no el reflejo de las incoherencias del codebase; que estén las **reglas no escritas** del proyecto, las que Claude no puede inferir de ningún archivo y que solo tú conoces («nada de jQuery», «los tests corren sobre la base de datos real»). Para releerlo sin salir de la sesión usa `/memory`, que lista los archivos `CLAUDE.md` cargados, o pide a Claude que te lo muestre. Bastan diez minutos ahora para ahorrarte correcciones repetidas en cada sesión futura (el [capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory) trata en detalle qué poner en el archivo, con ejemplos completos).

### 3.4 Paso 4: primera petición

Vuelve a la sesión de Claude y escribe el primer prompt:

```
Analiza la estructura del plugin y explícame:
1. Cómo está organizado el código (namespaces, patrones)
2. Cómo se registra el bloque de Gutenberg
3. Dónde se gestionan los controles de acceso
No modifiques nada, solo explora e informa.
```

Claude leerá los archivos relevantes, producirá un análisis y se detendrá a la espera de nuevas instrucciones.

> **Atención al modo de arranque**: desde la v2.1.284 las sesiones interactivas arrancan en auto mode en todos los planes, así que Claude modifica la mayoría de los archivos y ejecuta la mayoría de los comandos sin preguntar. La frase «No modifiques nada» es una instrucción, no un bloqueo. Para una exploración de verdad en solo lectura pulsa `Shift+Tab` hasta ver `plan mode on` (o arranca con `claude --permission-mode plan`): en Plan Mode las modificaciones quedan bloqueadas hasta que apruebes un plan ([capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)). Si prefieres aprobar cada acción, el modo Manual se obtiene con el primer `Shift+Tab` desde el auto mode o con `claude --permission-mode manual`. Cómo funciona el auto mode y su clasificador se explica en la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

### 3.5 Paso 5: sal de la sesión

```
/exit
```

O bien `/quit`, que es un alias, o `Ctrl+D` pulsado dos veces (la primera pulsación solo muestra una sugerencia de confirmación). Si estás conectado a una sesión en background, `/exit` se limita a desconectarte y la sesión sigue trabajando. Salir no descarta nada: la conversación queda guardada en la máquina, junto con las demás sesiones del proyecto, y podrás retomarla exactamente donde la dejaste, con todo el contexto acumulado (es el Paso 6, justo debajo). Por eso conviene cerrar la sesión sin reparos cuando has terminado un bloque de trabajo, en vez de dejarla abierta durante días acumulando contexto.

### 3.6 Paso 6: retoma donde lo dejaste

Cuando vuelvas al proyecto:

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

El flag `--continue` (forma corta `-c`) carga la sesión más reciente de este directorio. Las alternativas:

- `claude --resume` (o `-r`) muestra una lista de sesiones pasadas entre las que elegir, y acepta también el ID o el nombre de una sesión (`claude --resume auth-refactor`);
- el nombre se asigna con `--name` al arrancar o con `/rename` durante el trabajo;
- dentro de una sesión ya abierta hace lo mismo `/resume [sesión]`;
- en la lista también aparecen, marcadas `bg`, las sesiones en background: desde la v2.1.285 retomar una que aún está en ejecución la abre directamente en este terminal.

---

> ← [2. Instalación y configuración](02-instalacion.md) | [Índice](README.md) | [4. Comandos y atajos esenciales](04-comandos.md) →
