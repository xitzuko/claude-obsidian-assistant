# 🧠 Claude + Obsidian: tu asistente personal con memoria

Un tutorial y una plantilla lista para convertir **Obsidian** en el cerebro de un asistente personal con **Claude Code**.

Claude lee y escribe directo en tus notas. Con eso:
- organiza tu día con un briefing cada mañana, que puede correr solo al prender la PC;
- lleva tus proyectos y tareas;
- recuerda quién eres y cómo te gusta trabajar;
- y va construyendo un **wiki personal** que crece con cada artículo, video o nota que le des.

> **Dos ediciones:** esta es la de **Claude** (Claude Pro/Max o API key). Si no tienes Claude Pro, usa la **[edición gratis con Gemini CLI](https://github.com/xitzuko/obsidian-ai-assistant-free)**.
> Las dos tienen instalador automático (sección 3).

> No es una app ni un plugin. Son **carpetas de notas + un archivo de instrucciones (`CLAUDE.md`)**. Todo es texto plano en tu PC y lo puedes cambiar como quieras.

---

## 📖 Índice
1. [Cómo funciona](#1-cómo-funciona)
2. [Qué necesitas](#2-qué-necesitas) · [sin Claude Pro](SIN-CLAUDE-PRO.md)
3. [Instalación (15 min)](#3-instalación-15-min)
4. [Primeros pasos](#4-primeros-pasos)
5. [Los comandos](#5-los-comandos)
6. [El wiki que se escribe solo](#6-el-wiki-que-se-escribe-solo)
7. [Extra: morning automático al prender la PC](#7-extra-morning-automático-al-prender-la-pc)
8. [Extra: sincronizar varias PCs con GitHub](#8-extra-sincronizar-varias-pcs-con-github)
9. [Extra: el dashboard](#9-extra-el-dashboard)
10. [Personalízalo](#10-personalízalo)
11. [Problemas comunes](#11-problemas-comunes)

---

## 1. Cómo funciona

```
      Tú ──"morning" / "ingest" / "ask: ..."──►  Claude Code
                                                    │
                       1. lee CLAUDE.md (sus reglas y rutinas)
                       2. lee About Me.md (quién eres)
                       3. lee y escribe tus notas
                                                    │
                                                    ▼
                          ┌──────── Vault de Obsidian ────────┐
                          │ About Me.md   Daily/   Projects/  │
                          │ Inbox/        Raw/     Wiki/      │
                          └───────────────────────────────────┘
                                                    │
      Tú ◄──────── lees todo bonito en Obsidian ────┘
```

La clave es **`CLAUDE.md`**. Claude Code lee automáticamente ese archivo al abrir una carpeta, así que ahí van su personalidad, sus reglas y sus rutinas. Escribes "morning" y Claude sigue la receta que está ahí.

**Obsidian** es solo la ventana bonita para leer las notas: enlaces, grafo, checkboxes. Claude no necesita Obsidian abierto; trabaja directo sobre los archivos `.md`.

### Las carpetas
| Carpeta | Quién escribe | Para qué |
|---|---|---|
| `CLAUDE.md` | tú (y Claude propone cambios) | El "cerebro": reglas, personalidad y rutinas |
| `About Me.md` | tú + Claude | Quién eres, metas, personas, cumpleaños. Se lee en cada sesión. |
| `Inbox/` | tú | Capturas rápidas sin ordenar |
| `Daily/` | tú + Claude | Una nota por día con briefing, tareas y log |
| `Projects/` | tú + Claude | Un archivo por proyecto: objetivo, siguientes acciones y log |
| `Raw/` | tú (**Claude nunca lo edita**) | Fuentes: artículos, transcripciones, PDFs |
| `Wiki/` | **solo Claude** | Conocimiento compilado de Raw y de tus conversaciones |
| `Reference/` | tú | Tus manuales (la lista de comandos está aquí) |
| `Templates/` | tú | Plantillas para la nota diaria y los proyectos |
| `Scripts/` | tú + Claude | Helpers de PowerShell (chequeo del wiki, del sistema, morning automático) y el dashboard web (`Scripts/hud/`) |

**La regla de oro:** `Daily/` y `Projects/` son para **hacer**. `Wiki/` es para **saber**.

---

## 2. Qué necesitas

- **Windows 10/11.** Los scripts son de PowerShell; en Mac o Linux todo lo demás funciona igual.
- **[Obsidian](https://obsidian.md)**, gratis.
- **[Claude Code](https://claude.com/claude-code)**, con una suscripción de Claude (Pro o Max) o una API key. Se usa desde:
  - la app **Claude Desktop**, en la pestaña **Code** (lo más fácil), o
  - la terminal, con el comando `claude`.

> 💸 **¿No tienes Claude Pro?**
> - **Gratis:** usa la edición gratuita, que corre con Gemini CLI: **[obsidian-ai-assistant-free](https://github.com/xitzuko/obsidian-ai-assistant-free)**.
> - **Pago por uso:** esta misma edición con una API key, o con otras herramientas. Guía: **[Usar el sistema sin Claude Pro](SIN-CLAUDE-PRO.md)**.

---

## 3. Instalación (15 min)

### ⚡ Instalación automática (recomendada, Windows)
Abre **PowerShell** (no hace falta como administrador) y pega:
```powershell
irm https://raw.githubusercontent.com/xitzuko/claude-obsidian-assistant/main/install.ps1 | iex
```
El script:
1. te pregunta dónde crear el vault (por defecto `C:\Users\<tú>\Asistente`) y nunca escribe en una carpeta con archivos;
2. descarga esta plantilla;
3. deja Obsidian configurado: plugins Templater, Dataview y Tasks, notas diarias en `Daily/` y adjuntos en `Raw/assets`;
4. instala lo que falte: Obsidian (con winget) y Claude Code (instalador oficial);
5. opcional: activa el morning automático (sección 7).

Al terminar, abre una terminal nueva, entra a la carpeta y escribe `claude`. Sigue en [4. Primeros pasos](#4-primeros-pasos).

> 💡 Antes de correr un script de internet, puedes leerlo: [install.ps1](install.ps1).
> Si Obsidian pregunta *"Trust author and enable plugins"*, elige confiar: son los 3 plugins de arriba.

### Instalación manual

### Paso 1: Descarga la plantilla
Elige una opción:
- **Opción A (fácil):** botón verde **Code → Download ZIP**, descomprímelo y renombra la carpeta. Por ejemplo, `C:\Asistente`.
- **Opción B (con git):** **Use this template** → crea tu repo **privado** → clónalo.

> 🔒 Si usas GitHub, que tu copia sea **privada**. Tus notas diarias y tu About Me son personales.

### Paso 2: Ábrela en Obsidian
1. Obsidian → **Open folder as vault** → elige tu carpeta.
2. Settings → **Community plugins** → **Turn on** → **Browse**, e instala y activa:
   - **Templater:** en sus opciones, *Template folder location* = `Templates`.
   - **Dataview:** sirve para tablas y consultas.
   - **Tasks:** checkboxes con fechas 📅.
3. Settings → **Daily notes** (plugin core): carpeta `Daily`, formato `YYYY-MM-DD`, plantilla `Templates/Nota diaria`.
4. Opcional: Settings → **Files and links** → *Default location for new attachments* = `Raw/assets`.

### Paso 3: Instala Claude Code
- **Con la app:** instala [Claude Desktop](https://claude.ai/download), inicia sesión y abre la pestaña **Code**.
- **Con la terminal:** en PowerShell corre
  ```powershell
  irm https://claude.ai/install.ps1 | iex
  ```
  Después escribe `claude` y sigue el login.

### Paso 4: Abre el vault en Claude Code
- **App:** pestaña **Code** → elige la carpeta del vault.
- **Terminal:**
  ```powershell
  cd C:\Asistente
  ```
  ```powershell
  claude
  ```

Listo. Claude ya leyó tu `CLAUDE.md`.

---

## 4. Primeros pasos

1. **Preséntate.** Escribe:
   > entrevístame para llenar About Me

   Claude te hace preguntas y llena el archivo. Entre más le cuentes (metas, horario, personas importantes y sus cumpleaños), mejores serán los briefings.
2. **Tu primer día.** Escribe `morning`. Crea la nota de hoy y te da tus 3 prioridades.
3. **Un proyecto.** Escribe `new project: Aprender guitarra`.
4. **Algo para el wiki.** Pega un artículo o la transcripción de un video en `Raw/` y escribe `ingest`.
5. **Al final del día,** escribe `end of day`.

---

## 5. Los comandos

| Escribe | Qué pasa |
|---|---|
| `morning` | Nota del día, tareas arrastradas (avisa si llevan días), fechas vencidas, cumpleaños cercanos y top 3 |
| `capture: <texto>` | Guarda una idea en `Inbox/` |
| `process inbox` | Propone a dónde va cada captura y la mueve cuando apruebas |
| `new project: <nombre>` | Crea un proyecto y te pregunta el objetivo |
| `end of day` | Resume el día y deja tareas para mañana |
| `weekly review` | Repasa los últimos 7 días y fija las 3 prioridades de la semana |
| `ingest` | Convierte lo nuevo de `Raw/` en páginas del wiki |
| `ask: <pregunta>` | Responde usando tu wiki, con citas |
| `lint` | Revisa la salud del wiki: contradicciones, links rotos, huecos |
| `system check` | Batería, disco, RAM y procesos pesados |
| `find big files in <carpeta>` | Los archivos más pesados |
| `hud` | Abre el dashboard web, con chat |
| `clean downloads` | Reporta qué sobra en Descargas (no borra sin preguntar) |

También puedes hablarle normal: *"¿qué tengo pendiente esta semana?"*, *"¿qué decidí sobre X?"*, *"muévele la fecha a esta tarea"*.

---

## 6. El wiki que se escribe solo

Está basado en el patrón **LLM Wiki**: tú juntas fuentes y la IA las compila en un wiki enlazado.

1. Guardas una fuente en `Raw/`: un artículo con el **Obsidian Web Clipper**, la transcripción de un video, un PDF o tus notas.
2. Escribes `ingest`.
3. Claude:
   - te dice los puntos clave;
   - crea `Wiki/sources/src - <título>.md`;
   - actualiza o crea las páginas de **temas** y **entidades** relacionadas;
   - **marca las contradicciones** si algo choca con lo que ya sabías;
   - actualiza `Wiki/index.md` y `Wiki/log.md`.
4. Luego preguntas `ask: ...` y te responde citando tus propias fuentes.

Con el tiempo, abre la **vista de grafo** de Obsidian: verás cómo se conectan las ideas.

Las reglas que lo mantienen ordenado:
- `Raw/` nunca se edita: es la fuente de verdad.
- Todo en el wiki lleva su fuente.
- Las buenas respuestas se guardan en `Wiki/answers/`.
- `Scripts/wiki-status.ps1` detecta lo pendiente, las páginas huérfanas y los links rotos.

---

## 7. Extra: morning automático al prender la PC

Al iniciar sesión en Windows, Claude corre el `morning` solo y te abre la nota del día con el briefing ya escrito.

Necesitas el comando `claude` instalado (Paso 3, opción terminal) y haber iniciado sesión al menos una vez. Luego corre:
```powershell
powershell -ExecutionPolicy Bypass -File C:\Asistente\Scripts\install-morning-task.ps1
```

Para probarlo sin reiniciar:
```powershell
Start-ScheduledTask -TaskName 'Assistant - Morning'
```

- Corre **una vez al día**. El log queda en `Scripts\logs\`.
- Para cambiar el idioma del briefing, agrega `-Language english` al comando de instalación.
- Para desactivarlo: Programador de tareas → *Assistant - Morning* → Deshabilitar.

---

## 8. Extra: sincronizar varias PCs con GitHub

Si usas el asistente en más de una PC (laptop + PC de escritorio):

1. Ten tu vault en un **repo privado** de GitHub (Paso 1, opción B).
2. En cada PC instala git y GitHub CLI, inicia sesión y clona:
   ```powershell
   winget install --id Git.Git -e
   ```
   ```powershell
   winget install --id GitHub.cli -e
   ```
   ```powershell
   gh auth login --web
   ```
   ```powershell
   gh auth setup-git
   ```
   ```powershell
   gh repo clone <tu-usuario>/<tu-repo> C:\Asistente
   ```
3. En Obsidian instala el plugin **Git** (de Vinzent03). En sus opciones activa *Auto commit-and-sync* cada 5 min, *Auto pull* cada 5 min y *Pull on startup*.
4. `CLAUDE.md` ya trae la sección **Control de versiones**: Claude hace `git pull` al empezar y commit + push después de cada rutina.

Si las dos PCs se prenden el mismo día, la primera escribe el briefing y la segunda solo lo descarga y abre la nota.

---

## 9. Extra: el dashboard

Dos paneles que leen las mismas notas:

| | Qué es | Cómo se abre |
|---|---|---|
| **Dashboard web** | Una página local (http://localhost:7777) con saludo, reloj, hábitos de la semana, pendientes, calendario, proyectos, editor de notas y **chat con Claude** | Abre `hud://open` en el navegador (guárdalo como marcador), escribe `hud` en Claude, o doble clic en `Scripts\hud.cmd` |
| **Dashboard de Obsidian** | La nota `Dashboard.md`: lo mismo dentro de Obsidian, más un mapa 3D de tu bóveda | Ábrela en Obsidian (usa Dataview, que el instalador deja listo) |

En los dos se marcan tareas y hábitos con un clic. Ninguno crea notas por su cuenta.

**El dashboard web se edita como Notion.**
- En el menú lateral, **Páginas** trae *Inicio* y un *Student dashboard* (horario de clases, pomodoro, entregas y exámenes, apuntes recientes, plan de estudio). Al pasar el cursor por el título de la sección aparece **+**, que crea una página nueva; **···** junto a cada página la renombra, le cambia el icono o la portada, la duplica o la borra.
- Cada página es una cuadrícula de bloques. Al pasar el cursor sobre uno aparecen **+** (agrega otro debajo) y **⋮⋮** (arrástralo para moverlo; un clic abre su menú: configurar, duplicar, ancho completo, mover a otra página, eliminar). La esquina inferior derecha cambia su tamaño, y **Ctrl Z** deshace.
- El horario se llena con doble clic, una clase por línea: `Lun 07:00-08:30 Cálculo | Aula 1101`.
- El diseño se guarda en `Scripts/hud/layout.json` (si lo borras, vuelve el diseño de fábrica). La nota `Dashboard.md` de Obsidian no cambia: es fija.

**Configúralo** en `Scripts/hud/dashboard.json` (lo leen los dos):
- `assistant`: el nombre de tu asistente. `salutation`: cómo te llama (`"sir"`, tu nombre, o vacío).
- `title`, `icon` y `quote`: el encabezado.
- `habits`: tus hábitos. Con `"auto": "texto"`, el hábito se marca solo cuando completas una tarea que contiene ese texto.
- `study`: un plan de estudio opcional, con horario, fases, racha y cuenta regresiva. Cambia `"enabled": false` a `true` y pon tus fechas.
- `music`: un link de Spotify para el reproductor del menú.
- Fotos: el banner va en `Scripts/hud/banner/` y tu foto de perfil en `Scripts/hud/icon/`.

**El chat** usa tu sesión de Claude Code (`claude -p`), así que gasta del mismo plan. Sus permisos están en `dashboard.json` → `chat`: `permissionMode` puede ser `default`, `acceptEdits` (edita notas sin preguntar) o `plan` (solo lee), y `allowedTools` lista lo que puede hacer sin preguntar. Lo demás se deniega solo, porque en la web no hay ventana para aprobar.

**Voz (opcional):** `powershell -ExecutionPolicy Bypass -File Scripts\setup-voice.ps1` instala el dictado local (whisper.cpp) y voces gratis (edge-tts, necesita Python). Después, botón del micrófono o `Ctrl Espacio`.

**El enlace `hud://open`** arranca el servidor si está apagado y abre la página. El instalador lo registra; si instalaste a mano, corre una vez `powershell -ExecutionPolicy Bypass -File Scripts\register-hud-link.ps1` (en cada PC, y otra vez si mueves el vault). La primera vez el navegador pregunta si abrir *Windows PowerShell*: marca *permitir siempre*.

El servidor solo escucha en tu PC (localhost) y se apaga solo tras 30 min sin la página abierta. Para apagarlo ya: el botón ⏻ o `Scripts\hud.ps1 -Stop`. Si el vault tiene remoto de GitHub (sección 8), lo que marques en la web se sube solo.

---

## 10. Personalízalo

Todo vive en `CLAUDE.md`. Ábrelo y cámbialo:
- **Personalidad:** formal, relajado, sarcástico, como un mayordomo inglés… tú decides.
- **Rutinas nuevas.** Agrega una sección como esta:
  ```markdown
  ### "gym"
  1. Lee Projects/Gym.md y dime qué toca hoy según el día de la semana.
  2. Cuando termine, anota peso y repeticiones en el log del proyecto.
  ```
- **Idioma:** Claude responde en el idioma en que le escribas.
- **Que lo mejore solo:** dile *"esta rutina no me sirve, propón un cambio a CLAUDE.md"*.

Idea de rutina divertida: una frase de despedida que apague la PC.
```markdown
### "buenas noches" (como despedida)
Apaga la PC en 10 s: `shutdown /s /t 10 /c "Buenas noches. Cancelar: shutdown /a"`, y responde con una línea.
No lo hagas si "buenas noches" es solo un saludo al empezar la conversación.
```

---

## 11. Problemas comunes

| Problema | Solución |
|---|---|
| Claude no sigue las rutinas | Revisa que abriste **la carpeta del vault** (donde está `CLAUDE.md`), no una subcarpeta. |
| Las plantillas salen con `<% tp... %>` | Templater no está activo, o su *Template folder* no es `Templates`. Claude las rellena igual cuando él crea la nota. |
| "running scripts is disabled" en PowerShell | Usa `powershell -ExecutionPolicy Bypass -File <script>` como en los ejemplos. |
| `claude` no se reconoce | Cierra y abre la terminal, o usa la ruta completa: `& "$env:USERPROFILE\.local\bin\claude.exe"` |
| El morning automático no corrió | Revisa `Scripts\logs\morning-<fecha>.log` y que exista la tarea *Assistant - Morning*. |
| `git push` rechazado | La otra PC subió algo. Corre `git pull --rebase` y después `git push`. |
| Obsidian Git dice "install Git for Windows" | Instala git (sección 8) y reinicia Obsidian. |
| `Dashboard.md` se ve como código | En Obsidian: *Settings → Dataview → Enable JavaScript Queries*. Y activa el snippet *asistente-hud* en *Appearance → CSS snippets*. |
| `hud://open` no hace nada | Corre `Scripts\register-hud-link.ps1` (falta registrarlo en esta PC, o moviste el vault). |
| El dashboard web no abre | Corre `Scripts\hud.ps1 -Stop` y vuelve a abrirlo. Si sigue, otro programa usa el puerto 7777: `Scripts\hud.ps1 -Port 7778`. |

---

### Créditos
- Patrón **LLM Wiki**: compilar fuentes en un wiki mantenido por la IA en lugar de solo buscar en ellas.
- Hecho con [Obsidian](https://obsidian.md) y [Claude Code](https://claude.com/claude-code).

Licencia MIT: úsalo, cópialo y modifícalo libremente.
