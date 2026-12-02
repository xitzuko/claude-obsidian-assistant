# Usar el sistema sin Claude Pro

Este sistema no depende de Claude en sí. Son **notas en texto plano + un archivo de instrucciones (`CLAUDE.md`)**. Cualquier asistente de IA que pueda **leer y escribir archivos en una carpeta** puede seguir las mismas rutinas (`morning`, `ingest`, `end of day`…).

> ✅ **Lo más fácil:** la **[edición gratis](https://github.com/xitzuko/obsidian-ai-assistant-free)** ya viene adaptada a Gemini CLI (opción B), con su propio instalador automático. Esta guía es para quien quiere otra opción.

> ⚠️ Precios, planes y límites gratuitos cambian seguido. Revisa la página oficial de cada herramienta antes de elegir.

---

## Resumen rápido

| Opción | Costo | Qué tan bien funciona | Para quién |
|---|---|---|---|
| **A. Claude Code con API key** | Pagas solo lo que usas | ⭐⭐⭐ Igual que con Pro | Quien lo usa poco o de vez en cuando |
| **B. Gemini CLI** | Gratis con API key de AI Studio (límites diarios, modelos Flash) | ⭐⭐ Muy bien para rutinas diarias | La opción gratis más fácil |
| **C. Codex CLI (OpenAI)** | Incluido en algunos planes de ChatGPT | ⭐⭐ Bien | Quien ya paga ChatGPT |
| **D. Modelo local (Ollama + opencode)** | Gratis y 100 % privado | ⭐ Básico; necesita buena PC | Privacidad total, sin internet |

Las rutinas son las mismas en todas. Lo único que cambia es **el nombre del archivo de instrucciones** que lee cada herramienta (paso "Truco del archivo de instrucciones", abajo).

---

## A. Claude Code con API key (sin suscripción)

Es exactamente el mismo sistema que con Pro. La diferencia es que pagas por uso en vez de una mensualidad.

1. Crea una cuenta en la [Claude Console](https://console.anthropic.com) y carga crédito (por ejemplo, 5 USD para probar).
2. **Pon un límite de gasto** en la Console (*Settings → Limits*), así nunca te llevas sorpresas.
3. Instala Claude Code:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
4. Abre el vault y corre `claude`. En el login elige **cuenta de Anthropic Console** (no la de suscripción).

**Para gastar menos:**
- Usa un modelo más barato para lo diario: escribe `/model` y elige Sonnet o Haiku.
- Escribe `/clear` cuando cambies de tema, para no arrastrar una conversación larga.
- Las rutinas pesadas (`ingest` de documentos largos, `lint` del wiki completo) son las que más consumen. Las ligeras (`morning`, `capture:`, `end of day`) cuestan poco.

---

## B. Gemini CLI (gratis)

El agente de terminal de Google. **Desde el 18 de junio de 2026 ya no acepta el login gratis con cuenta de Google**; el camino gratis es una API key de [Google AI Studio](https://aistudio.google.com/apikey) (modelos Flash, con límite diario).

1. Instala [Node.js](https://nodejs.org) (versión LTS):
   ```powershell
   winget install --id OpenJS.NodeJS.LTS -e
   ```
2. Instala Gemini CLI:
   ```powershell
   npm install -g @google/gemini-cli
   ```
3. Haz el **truco del archivo de instrucciones** (abajo) con el nombre `GEMINI.md`.
4. Abre el vault y arranca:
   ```powershell
   cd C:\Asistente
   ```
   ```powershell
   gemini
   ```
   La primera vez elige **Use Gemini API Key** y pega tu key de AI Studio. Nunca la guardes dentro del vault.

Escribe `morning` y sigue la misma receta.

---

## C. Codex CLI (OpenAI)

El agente de terminal de OpenAI. Se usa con una cuenta de ChatGPT (revisa qué planes lo incluyen) o con una API key de OpenAI.

1. Instala Node.js (igual que en B).
2. Instala Codex:
   ```powershell
   npm install -g @openai/codex
   ```
3. Haz el **truco del archivo de instrucciones** con el nombre `AGENTS.md`.
4. En el vault corre `codex` e inicia sesión.

---

## D. Modelo local, gratis y privado (Ollama + opencode)

Tus notas nunca salen de tu PC. A cambio, los modelos locales son menos listos: van bien para `capture:`, `morning` y tareas, y regular para `ingest` y `lint`.

- Necesitas una PC con **16 GB de RAM o más** (idealmente una tarjeta de video con 8 GB o más).
1. Instala [Ollama](https://ollama.com) y descarga un modelo que sepa usar herramientas (en la web de Ollama busca la etiqueta *tools*; uno mediano como `qwen3` es buen inicio):
   ```powershell
   ollama pull qwen3
   ```
2. Instala [opencode](https://opencode.ai) (agente de terminal de código abierto) y configúralo para usar Ollama, siguiendo su guía de *providers*.
3. Haz el **truco del archivo de instrucciones** con el nombre `AGENTS.md`.

---

## Truco del archivo de instrucciones

Cada herramienta busca un nombre distinto:

| Herramienta | Lee |
|---|---|
| Claude Code | `CLAUDE.md` |
| Gemini CLI | `GEMINI.md` |
| Codex CLI, opencode y la mayoría de los demás | `AGENTS.md` |

La forma más simple: **copia `CLAUDE.md` con el nombre nuevo**. En PowerShell, dentro del vault:
```powershell
Copy-Item CLAUDE.md GEMINI.md
```
(o `AGENTS.md`, según la herramienta).

Después, en la copia, cambia las menciones de "Claude" por el nombre que quieras darle a tu asistente. Si más adelante editas tus rutinas, edita **solo un archivo** y vuelve a copiarlo, para que no se desincronicen.

---

## Lo que hay que ajustar

- **Morning automático** (`Scripts/morning-auto.ps1`): llama a `claude -p`. Con otra herramienta, cambia esa línea por su modo no interactivo (`gemini -p "..."` en Gemini CLI, `codex exec "..."` en Codex).
- **Permisos:** cada herramienta pregunta antes de editar archivos o correr comandos. Al principio acepta uno por uno; cuando confíes en las rutinas, revisa en su documentación cómo permitir ediciones dentro del vault.
- **Calidad:** si una rutina sale mal con un modelo más pequeño, simplifícala en el archivo de instrucciones: pasos más cortos y numerados funcionan mejor.

---

## ¿Y sin terminal?

Si no quieres usar terminal, puedes usar el chat web de cualquier IA en **modo manual**: pega el contenido de `CLAUDE.md` y `About Me.md` al inicio de la conversación, pega la nota del día, pide `morning` y copia la respuesta a tu nota. Funciona, pero pierdes lo mejor del sistema: que la IA lea y escriba tus notas sola.
