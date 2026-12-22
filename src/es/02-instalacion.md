# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. Qué es Claude Code](01-claude-code.md) | [Índice](README.md) | [3. El primer proyecto de principio a fin](03-primer-proyecto.md) →

---

## 2. Instalación y configuración

### 2.1 Planes compatibles

Claude Code **no está incluido en el plan gratuito**: hace falta una suscripción Pro, Max, Ultra, Team o Enterprise, o bien una cuenta de la Claude Console con facturación por consumo. Como alternativa a una cuenta de Anthropic, una organización puede hacer pasar Claude Code por un proveedor cloud: Amazon Bedrock, Agent Platform de Google Cloud, Microsoft Foundry o Claude Platform on AWS. En ese caso no hace falta el login desde el navegador: se configuran las variables de entorno del proveedor y la facturación sigue el contrato cloud.

La tabla resume los planes, con los precios en dólares recogidos en claude.com/pricing el 30 de octubre de 2026 (impuestos excluidos; entre paréntesis el precio mensual con facturación anual):

| Plan | Coste (orientativo) | Indicado para |
|-------|-------------------|--------------|
| **Claude Pro** | 20 $/mes (17 $) | Uso individual moderado, desarrolladores freelance |
| **Claude Max** | 100 $/mes | Uso intensivo (5x Pro cada 5 horas y cada semana), acceso ampliado a Opus |
| **Claude Ultra** | 200 $/mes | Workflows casi autónomos, sesiones multiagente (10x Pro a la semana, sin el límite de las 5 horas) |
| **Team** | Puesto Standard 25 $ (20 $), Premium 125 $ (100 $) | Equipos de 2 a 150 personas, administración centralizada |
| **Enterprise** | 20 $/puesto (anual) más el uso a tarifas de API | Organizaciones con necesidades de compliance |
| **API (Claude Console)** | Pay-per-token | CI/CD, automatizaciones, uso esporádico |

> **Créditos de API incluidos**: desde el 7 de octubre de 2026 Max incluye 100 dólares al mes de créditos de API, Ultra 200 y Team hasta 500 compartidos entre los puestos; se gastan en la API y en el Agent SDK con una clave de la Console vinculada al plan, mientras que el uso con el login de la suscripción sigue descontándose de los límites del plan.

> **Nota**: el precio pay-per-token de la API depende del modelo. A 30 de octubre de 2026 va de los 0,10 $/0,50 $ por millón de tokens (entrada/salida) de Haiku 5.5 (hasta 100K tokens de prompt) a los 2 $/10 $ de Sonnet 5.5, los 4 $/20 $ de Opus 5.5 y hasta los 10 $/50 $ de Fable 5.1; la cronología con los precios de cada modelo está en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude) y las fichas detalladas están en el [Anexo D](anexo-d-modelos.md#anexo-d--cronología-de-los-modelos) (datos orientativos, comprueba siempre en el sitio de Anthropic).

### 2.2 Requisitos del sistema

- **macOS**: 13.0 (Ventura) o superior
- **Linux**: Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows**: Windows 10 (1809+), Windows 11 o Windows Server 2019+, de forma nativa o mediante WSL2 (recomendado); Git for Windows es opcional
- **Hardware**: al menos 4 GB de RAM, procesador x64 o ARM64
- **Shell**: Bash, Zsh, PowerShell o CMD
- **Conexión a internet**: siempre necesaria (el modelo se ejecuta en los servidores de Anthropic)

El método recomendado es el **native installer**, que tiene tres ventajas:

1. Ninguna dependencia de Node.js
2. Auto-update en segundo plano
3. Ninguno de los problemas de permisos típicos de `npm install -g`

No es el único camino: Claude Code se instala también con Homebrew (`brew install --cask claude-code`), con WinGet (`winget install Anthropic.ClaudeCode`), con los repositorios firmados apt, dnf y apk para Debian, Fedora, RHEL y Alpine, o bien mediante npm (sección 2.6). Con estos métodos, sin embargo, la actualización sigue siendo manual: Homebrew, WinGet y los gestores de paquetes de Linux no usan el auto-update del native installer.

Las secciones siguientes cubren la instalación en cada plataforma.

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
   - `-s` modo silencioso (sin barra de progreso)
   - `-S` muestra igualmente los errores si algo va mal
   - `-L` sigue las redirecciones HTTP
3. La pipe `|` pasa el script descargado directamente a `bash` para su ejecución
4. El script descarga el binario correcto para tu plataforma, lo coloca en `~/.local/bin` y configura el auto-update

> **Nota de seguridad**: ejecutar scripts descargados de internet a través de una pipe es una práctica que conviene sopesar. Si trabajas en contextos enterprise, descarga primero el script, inspecciónalo y después ejecútalo por separado.

Por defecto el installer sigue el canal `latest`, que recibe cada release en cuanto se publica. Quien prefiera más prudencia puede elegir el canal `stable`, que distribuye una versión de aproximadamente una semana antes y se salta las releases con regresiones importantes:

```bash
# Instala desde el canal stable en lugar de latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

El canal elegido en la instalación pasa a ser el de las actualizaciones automáticas; se cambia después desde `/config` o con el ajuste `autoUpdatesChannel` (`"latest"` o `"stable"`) en `settings.json`.

### 2.4 Instalación en Windows

Abre **PowerShell** y ejecuta (no hacen falta privilegios de administrador):

```powershell
# Descarga y ejecuta el script PowerShell oficial
irm https://claude.ai/install.ps1 | iex
```

**Cómo funciona:**

- `irm` es el alias de `Invoke-RestMethod`: descarga el contenido de la URL
- `iex` es el alias de `Invoke-Expression`: ejecuta el contenido descargado como script de PowerShell

Si trabajas en el símbolo del sistema clásico (CMD) existe un installer dedicado:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Si ves el error** `'irm' is not recognized`, estás en CMD en lugar de en PowerShell; si en cambio aparece `The token '&&' is not a valid statement separator`, has lanzado el comando para CMD dentro de PowerShell. El prompt de PowerShell muestra `PS C:\>`, el de CMD muestra solo `C:\>`.

**Git for Windows es opcional desde la v2.1.120.** Si está instalado, Claude Code usa Git Bash para la herramienta Bash y también tiene disponible la herramienta PowerShell; si falta, ejecuta los comandos de shell con la herramienta PowerShell. Instalarlo sigue siendo aconsejable, porque muchos ejemplos de la guía y muchos scripts de los proyectos dan por sentada una shell bash. Si Claude Code no encuentra Git Bash, indícale la ruta en `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Instalación mediante WSL2 (recomendada en Windows)

Para los proyectos Unix-like, WSL2 ofrece un entorno más limpio y compatible, y es el motivo por el que la recomiendo frente a la instalación nativa de la sección 2.4: tienes una shell bash de verdad, el mismo tooling (git, make, compiladores, gestores de versiones) que después se ejecutará en CI, y toda la documentación escrita para Linux funciona sin traducciones. Si desarrollas PHP, Node o Python destinados a servidores Linux, trabajar en WSL2 elimina de raíz toda una clase de sorpresas por diferencias de plataforma (separadores de ruta, finales de línea, permisos, scripts bash que en PowerShell no existen). Hay además un argumento de seguridad: la sandbox integrada de la herramienta Bash, que aísla los comandos que ejecuta Claude ([sección 9.8](09-seguridad.md#98-sandbox-y-managed-settings)), funciona en WSL2 pero no en Windows nativo ni en WSL1.

```powershell
# Instala WSL2 (requiere reiniciar)
wsl --install
```

Tras el reinicio, abre Ubuntu (instalado por defecto) y usa el comando de Linux:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

La instalación y el arranque de `claude` se hacen dentro del terminal de WSL, no desde PowerShell ni desde CMD. En el primer login puede ocurrir que el navegador de Windows no consiga llegar al servidor de callback local de Claude Code: en ese caso la página muestra un código, que hay que pegar en el terminal en el prompt `Paste code here if prompted`.

Dos precauciones prácticas para no echar a perder la ventaja. La primera tiene que ver con **dónde viven los repositorios**: clónalos dentro del sistema de archivos de Linux (`~/proyectos/`), no bajo `/mnt/c/`, porque la E/S a través del puente entre los dos mundos es mucho más lenta y las sesiones de Claude Code, que leen y escriben bastantes archivos, lo notarían claramente. La segunda tiene que ver con el **editor**: con la extensión Remote-WSL de VS Code abres los proyectos directamente en el entorno Linux y el terminal integrado ya es la shell adecuada para lanzar `claude`. La desventaja honesta de WSL2 es el coste inicial de un segundo entorno que mantener (actualizaciones, dotfiles, credenciales de Git duplicadas): si tu trabajo es por completo nativo de Windows, la instalación con PowerShell de la sección 2.4 sigue siendo la opción más sencilla.

### 2.6 Instalación alternativa mediante npm

Si tienes motivos concretos para usar npm (por ejemplo, entornos donde npm es el estándar):

```bash
# El paquete requiere Node.js 22 o superior
npm install -g @anthropic-ai/claude-code
```

El paquete npm instala el mismo binario nativo que el installer, y el comando `claude` no usa Node.js durante la ejecución: con una versión de Node más antigua npm imprime un aviso `EBADENGINE`, pero la instalación se completa. Para actualizar usa `npm install -g @anthropic-ai/claude-code@latest` y evita `npm update -g`, que respeta el rango de versiones de la instalación original y podría no llevarte a la última release. Para fijar una versión concreta no hace falta npm: el native installer también la acepta como argumento (`bash -s 2.1.89`, por ejemplo).

> **No uses `sudo`**. Si obtienes errores de permisos, la solución correcta es usar `nvm` (Node Version Manager), que instala Node en tu directorio home y evita el problema de raíz.

### 2.7 Comprobar la instalación

Tras la instalación, comprueba que todo funciona:

```bash
# Comprueba la versión instalada
claude --version

# Diagnóstico de la instalación y de los ajustes, en solo lectura
claude doctor
```

El comando `claude doctor` es tu mejor amigo cuando algo falla: sin abrir una sesión imprime el estado de la instalación, los errores de validación de los archivos de ajustes y los avisos con la corrección sugerida, además del resultado de la última actualización automática. No hay que confundirlo con `/doctor`, que se lanza dentro de una sesión: es una skill que hace una comprobación más amplia (instalaciones duplicadas, `PATH`, skills, servidores MCP y plugins sin usar, hooks lentos) y, tras pedir confirmación, puede además aplicar las correcciones. Desde la v2.1.283 `/doctor prompt-audit` examina en cambio tus `CLAUDE.md`, las skills y las demás instrucciones en busca de indicaciones obsoletas o en conflicto.

Para actualizar de inmediato, sin esperar a la comprobación en segundo plano, usa `claude update`. Si has instalado con Homebrew o WinGet (sección 2.2), usa en su lugar el comando de actualización del gestor de paquetes: `brew upgrade --cask claude-code` o `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Autenticación

En el primer arranque, `claude` abre el navegador para el OAuth:

```bash
cd ~/mi-proyecto
claude
```

Inicia sesión con tu cuenta de Anthropic (la del plan Pro, Max, Ultra, Team o Enterprise): la sesión se guarda y persiste entre reinicios del terminal. Si el navegador no se abre, pulsa `c` para copiar la URL de login; si tras acceder el navegador muestra un código en lugar de volver al terminal, pégalo en el prompt `Paste code here if prompted`. El mismo login está disponible también fuera de la sesión, con tres subcomandos:

- `claude auth login` para acceder (con `--console` usas la Claude Console y la facturación por consumo en lugar de la suscripción)
- `claude auth status` para comprobar el estado, que sale con código 0 si estás autenticado y 1 en caso contrario
- `claude auth logout` para desconectarte

**Para entornos headless** (CI/CD, servidores) tienes dos caminos. Con una suscripción puedes generar un token OAuth válido durante un año con `claude setup-token` y ponerlo en la variable `CLAUDE_CODE_OAUTH_TOKEN`: el comando lo imprime en el terminal sin guardarlo, y el token solo puede hacer peticiones al modelo. Con la facturación por consumo usas en cambio una API key de la Claude Console:

```bash
# Añade a ~/.zshrc, ~/.bashrc o ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Cuidado con la API key olvidada**: si `ANTHROPIC_API_KEY` está definida, en modo interactivo Claude Code pregunta la primera vez si usarla y, si lo apruebas, la usa en lugar de la suscripción, con cargo por consumo; en modo no interactivo (`-p`) la usa siempre. Si quieres volver a la suscripción, elimina la variable (`unset ANTHROPIC_API_KEY`) y comprueba con `/status` qué credencial está activa.

Si usas varias cuentas, por ejemplo una de trabajo y otra personal, asigna a cada una su propio directorio de configuración con la variable `CLAUDE_CONFIG_DIR`: cada directorio tiene ajustes, historial de sesiones y login separados. Un alias hace el cambio inmediato, por ejemplo:

```bash
# claude-work usa la cuenta de trabajo, claude sigue siendo la personal
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

---

> ← [1. Qué es Claude Code](01-claude-code.md) | [Índice](README.md) | [3. El primer proyecto de principio a fin](03-primer-proyecto.md) →
