# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. Qué es Claude Code](01-claude-code.md) | [Índice](README.md) | [3. El primer proyecto de principio a fin](03-primer-proyecto.md) →

---

## 2. Instalación y configuración

### 2.1 Planes compatibles

Claude Code **no está incluido en el plan gratuito**. Hace falta una suscripción Pro, Max, Ultra, Team o Enterprise, o bien una cuenta de la Claude Console con facturación por consumo.

Una organización también puede usar Claude Code a través de un proveedor cloud: Amazon Bedrock, Agent Platform de Google Cloud, Microsoft Foundry o Claude Platform on AWS. En lugar del login desde el navegador se configuran las variables de entorno del proveedor, y se paga con el contrato cloud.

Los precios están en dólares, sin impuestos, recogidos en claude.com/pricing el 22 de diciembre de 2026. Entre paréntesis figura el precio mensual con facturación anual.

<!-- comprobado el 22 de diciembre de 2026 en claude.com/pricing (precios de los planes y de la API) -->

| Plan | Coste (orientativo) | Indicado para |
|-------|-------------------|--------------|
| **Claude Pro** | 20 $/mes (17 $) | Uso individual moderado, desarrolladores freelance |
| **Claude Max** | 100 $/mes | Uso intensivo (5x Pro cada 5 horas y cada semana), Fable incluido hasta la mitad del límite semanal |
| **Claude Ultra** | 200 $/mes | Workflows casi autónomos, sesiones multiagente (10x Pro a la semana, sin el límite de las 5 horas para las cuentas verificadas) |
| **Team** | Puesto Standard 25 $ (20 $), Premium 125 $ (100 $) | Equipos de 2 a 150 personas, administración centralizada |
| **Enterprise** | 20 $/puesto (anual, mínimo 20 puestos) más el uso a tarifas de API | Organizaciones con necesidades de compliance |
| **API (Claude Console)** | Pay-per-token | CI/CD, automatizaciones, uso esporádico |

> **Créditos de API incluidos**: cada mes Max incluye 100 dólares de créditos de API, Ultra 200 y Team hasta 500 compartidos entre los puestos. Se activan desde los ajustes de facturación de claude.ai, vinculando una organización de la Console. Valen para la API y el Agent SDK, con una clave de esa organización, no para las sesiones interactivas de Claude Code. Los créditos no usados caducan al final de cada ciclo de facturación.

> **Nota**: con la facturación por consumo el precio depende del modelo. Encontrarás la lista de precios en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude) y las fichas en el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos).

### 2.2 Requisitos del sistema

- **macOS**: 13.0 (Ventura) o superior
- **Linux**: Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows**: Windows 10 (1809+), Windows 11 o Windows Server 2019+, de forma nativa o mediante WSL2 (recomendado); Git for Windows es opcional
- **Hardware**: al menos 4 GB de RAM, procesador x64 o ARM64
- **Shell**: Bash, Zsh, PowerShell o CMD
- **Conexión a internet**: siempre necesaria (el modelo se ejecuta en los servidores de Anthropic)

El método recomendado es el **native installer**, por tres motivos:

1. No depende de Node.js
2. Se actualiza solo en segundo plano
3. Evita los problemas de permisos típicos de `npm install -g`

Si prefieres un gestor de paquetes, tienes estas alternativas:

- **Homebrew**: `brew install --cask claude-code` sigue el canal `stable`, con cerca de una semana de retraso. Para tener enseguida las novedades instala `claude-code@latest`
- **WinGet**: `winget install Anthropic.ClaudeCode`
- **apt, dnf y apk**: repositorios firmados para Debian, Fedora, RHEL y Alpine
- **npm**: véase la sección 2.6

Homebrew, WinGet y los gestores de paquetes de Linux no se actualizan solos. Con Homebrew y WinGet puedes activar la actualización automática mediante la variable `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1`.

### 2.3 Instalación en macOS y Linux

Abre el terminal y ejecuta:

```bash
# Descarga y ejecuta el script de instalación oficial
curl -fsSL https://claude.ai/install.sh | bash
```

**Qué hace este comando, paso a paso:**

1. `curl` descarga el script desde la URL de Anthropic
2. `-fsSL` son cuatro flags combinados:
   - `-f` hace que curl falle en caso de error HTTP (evita ejecutar páginas de error)
   - `-s` activa el modo silencioso (sin barra de progreso)
   - `-S` muestra igualmente los errores si algo va mal
   - `-L` sigue las redirecciones HTTP
3. La pipe `|` pasa el script a `bash`, que lo ejecuta
4. El script descarga el binario para tu plataforma, lo coloca en `~/.local/bin` y configura el auto-update

> **Nota de seguridad**: antes de ejecutar un script descargado de internet conviene saber qué contiene. En un contexto enterprise descárgalo, léelo y después ejecútalo por separado.

El installer sigue el canal `latest`, que recibe cada release en cuanto se publica. Si prefieres más prudencia, elige `stable`: distribuye una versión de hace aproximadamente una semana y se salta las releases con regresiones importantes.

```bash
# Instala desde el canal stable en lugar de latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

El canal elegido vale también para las actualizaciones automáticas. Se cambia desde `/config` o con la opción `autoUpdatesChannel` (`"latest"` o `"stable"`) en `settings.json`. Un modelo recién salido puede requerir una versión que `stable` todavía no distribuye: para usarlo enseguida hace falta `latest`.

### 2.4 Instalación en Windows

Abre **PowerShell** y ejecuta (no hacen falta privilegios de administrador):

```powershell
# Descarga y ejecuta el script PowerShell oficial
irm https://claude.ai/install.ps1 | iex
```

**Cómo funciona:**

- `irm` es el alias de `Invoke-RestMethod`: descarga el contenido de la URL
- `iex` es el alias de `Invoke-Expression`: ejecuta el contenido descargado como script de PowerShell

Para el símbolo del sistema clásico (CMD) hay un installer dedicado:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Si ves un error**, comprueba en qué shell estás: el prompt de PowerShell muestra `PS C:\>`, el de CMD solo `C:\>`. Con `'irm' is not recognized` estás en CMD y has usado el comando para PowerShell. Con `The token '&&' is not a valid statement separator` es al revés.

**Git for Windows es opcional desde la v2.1.120.** Si está instalado, Claude Code usa Git Bash para la herramienta Bash y dispone también de la herramienta PowerShell. Si falta, ejecuta los comandos solo con PowerShell. Te aconsejo instalarlo de todos modos: muchos ejemplos de la guía y muchos scripts de los proyectos dan por sentada una shell bash.

Si Claude Code no encuentra Git Bash, indica su ruta en `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Instalación mediante WSL2 (recomendada en Windows)

WSL2 es un entorno Linux dentro de Windows. Lo recomiendo en lugar de la instalación nativa de la sección 2.4 por tres motivos:

- Tienes una shell bash de verdad y las mismas herramientas (git, make, compiladores) que se ejecutan en CI. También las guías escritas para Linux valen tal cual.
- Si desarrollas PHP, Node o Python para servidores Linux, evitas las diferencias de plataforma: separadores de ruta, finales de línea, permisos, scripts bash que en PowerShell no existen.
- La sandbox integrada de la herramienta Bash, que aísla los comandos que ejecuta Claude ([sección 9.8](09-seguridad.md#98-sandbox-y-managed-settings)), funciona en WSL2 pero no en Windows nativo ni en WSL1.

Abre PowerShell e instala WSL2:

```powershell
# Instala WSL2 (requiere reiniciar)
wsl --install
```

Tras el reinicio, abre Ubuntu (instalado por defecto) y usa el comando de Linux:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

A partir de aquí lanza `claude` siempre desde el terminal de WSL, no desde PowerShell ni desde CMD. En el primer login puede ocurrir que el navegador no se abra, o que muestre un error de conexión con `localhost`. En ese caso:

1. Pulsa `c` para copiar la URL de login
2. Ábrela en el navegador e inicia sesión
3. Cuando aparezca el código, pégalo en el prompt `Paste code here if prompted`

Dos precauciones para trabajar bien en WSL2:

- **Repositorios**: clónalos dentro del sistema de archivos de Linux (`~/proyectos/`), no bajo `/mnt/c/`. El acceso a los discos de Windows es mucho más lento, y Claude Code lee y escribe bastantes archivos.
- **Editor**: con la extensión Remote-WSL de VS Code abres los proyectos directamente en el entorno Linux. El terminal integrado ya es la shell adecuada para lanzar `claude`.

Eso sí, WSL2 es un segundo entorno que mantener, con actualizaciones, dotfiles y credenciales de Git duplicadas. Si trabajas solo con herramientas de Windows, la instalación de la sección 2.4 es más sencilla.

### 2.6 Instalación alternativa mediante npm

Usa npm solo si tienes un motivo concreto, por ejemplo un entorno donde es el estándar:

```bash
# El paquete requiere Node.js 18 o superior
npm install -g @anthropic-ai/claude-code
```

El paquete npm instala el mismo binario nativo que el installer, y el comando `claude` no usa Node.js durante la ejecución. Con una versión de Node más antigua npm imprime un aviso `EBADENGINE`, pero la instalación se completa.

Para actualizar usa `npm install -g @anthropic-ai/claude-code@latest`. Evita `npm update -g`, que podría no llevarte a la última release. Para fijar una versión concreta no hace falta npm: el native installer también la acepta como argumento (`bash -s 2.1.89`, por ejemplo).

> **No uses `sudo`**. Si obtienes errores de permisos, usa `nvm` (Node Version Manager): instala Node en tu directorio home y el problema no se presenta.

### 2.7 Comprobar la instalación

Tras la instalación abre una ventana nueva del terminal y comprueba que todo funciona:

```bash
# Comprueba la versión instalada
claude --version

# Diagnóstico de la instalación y de los ajustes, en solo lectura
claude doctor
```

Si no se encuentra el comando `claude`, la carpeta de instalación todavía no está en el `PATH`. La [guía de resolución de problemas](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) explica cómo añadirla.

Cuando algo falla, empieza por `claude doctor`. Sin abrir una sesión imprime el estado de la instalación, los errores en los archivos de configuración, los avisos con la corrección sugerida y el resultado de la última actualización automática.

Dentro de una sesión está en cambio `/doctor`, una skill que hace una comprobación más amplia: instalaciones duplicadas, `PATH`, skills, servidores MCP y plugins sin usar, hooks lentos. Si lo confirmas, aplica también las correcciones. Desde la v2.1.283 `/doctor prompt-audit` busca indicaciones obsoletas o en conflicto en tus `CLAUDE.md`, en las skills y en las demás instrucciones; desde la v2.1.354 revisa también las memorias guardadas.

Para actualizar de inmediato, sin esperar a la comprobación en segundo plano, usa `claude update`. Si has instalado con Homebrew o WinGet, usa el comando del gestor de paquetes: `brew upgrade --cask claude-code` o `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Autenticación

Entra en la carpeta de un proyecto y arranca Claude Code. En el primer arranque `claude` abre el navegador para el login:

```bash
cd ~/mi-proyecto
claude
```

Inicia sesión con tu cuenta de Anthropic, la del plan Pro, Max, Ultra, Team o Enterprise. La sesión se guarda y sigue siendo válida aunque reinicies el terminal. Si el navegador no se abre, pulsa `c` para copiar la URL de login. Si el navegador muestra un código, pégalo en el prompt `Paste code here if prompted`.

También puedes gestionar el login fuera de la sesión, con tres subcomandos:

- `claude auth login` para acceder (con `--console` usas la Claude Console y la facturación por consumo en lugar de la suscripción)
- `claude auth status` para comprobar el estado: sale con código 0 si estás autenticado y 1 en caso contrario
- `claude auth logout` para desconectarte

#### Entornos sin navegador

Para CI/CD y servidores tienes dos caminos. Con una suscripción generas un token OAuth válido durante un año con `claude setup-token` y lo pones en la variable `CLAUDE_CODE_OAUTH_TOKEN`. El comando imprime el token en el terminal sin guardarlo, y el token solo puede hacer peticiones al modelo.

Con la facturación por consumo usas en cambio una API key de la Claude Console:

```bash
# Añade a ~/.zshrc, ~/.bashrc o ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Cuidado con la API key olvidada**: si `ANTHROPIC_API_KEY` está definida, Claude Code pregunta una vez si usarla. Si lo apruebas, la usa en lugar de la suscripción, con cargo por consumo. En modo no interactivo (`-p`) la usa siempre, sin preguntar. Para volver a la suscripción elimina la variable (`unset ANTHROPIC_API_KEY`) y comprueba con `/status` qué credencial está activa.

#### Dos cuentas en la misma máquina

Si usas varias cuentas, por ejemplo una de trabajo y otra personal, asigna a cada una un directorio de configuración con la variable `CLAUDE_CONFIG_DIR`. Cada directorio tiene configuración, historial de sesiones y login separados. En macOS, Linux y WSL se hace en tres pasos.

1. Añade un alias a `~/.zshrc` o `~/.bashrc` y abre un terminal nuevo:

```bash
# claude-work usa la cuenta de trabajo, claude sigue siendo la personal
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

2. Lanza `claude-work` e inicia sesión con la cuenta de trabajo. El login solo se pide la primera vez.

3. Si quieres tus instrucciones personales también en ese perfil, enlázalas. Desde la v2.1.347, cuando `CLAUDE_CONFIG_DIR` está definida, Claude Code ya no carga el `CLAUDE.md` ni las reglas que están en `~/.claude`:

```bash
# Importa el CLAUDE.md personal en el perfil de trabajo
echo '@~/.claude/CLAUDE.md' >> ~/.claude-work/CLAUDE.md

# Enlaza también la carpeta de las reglas, si la usas
ln -s ~/.claude/rules ~/.claude-work/rules
```

Sáltate el tercer paso si prefieres mantener separadas también las instrucciones. En el alias la tilde funciona porque la expande la shell. Si en cambio defines la variable en el bloque `env` de tu `settings.json`, escribe la ruta absoluta: ahí `~` no se expande.

---

> ← [1. Qué es Claude Code](01-claude-code.md) | [Índice](README.md) | [3. El primer proyecto de principio a fin](03-primer-proyecto.md) →
