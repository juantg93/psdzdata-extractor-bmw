<div align="center">

# MapManager · PSdZData Extractor

**Crea, a partir de un archivo TAL, un pack de psdzdata reducido — justo lo necesario para esa
actualización, en lugar de un psdzdata completo de ~300&nbsp;GB.**

[📥 Descargar la última versión](releases/latest) ·
[🌐 mapmanager.app](https://mapmanager.app) ·
[💬 Telegram](https://t.me/mapmanagerservices)

🇪🇸 [Español](#español) &nbsp;|&nbsp; 🇬🇧 [English](#english)

</div>

---

## Español

### ¿Qué es esto?

Cuando E-Sys calcula una actualización de software de un BMW, genera un archivo **TAL**: la lista
exacta de piezas de software que hay que instalar. Para aplicar esa actualización hace falta un
**psdzdata**, y la instalación completa de BMW ocupa alrededor de 300&nbsp;GB.

**PSdZData Extractor** crea un psdzdata personalizado a partir de un TAL: lee qué pide, lo busca en un
psdzdata completo ya instalado en tu equipo y genera un archivo comprimido (`.7z`) con las carpetas
base para conectar con el coche más el software de ese TAL, con la misma estructura de carpetas que el
original.

Es una herramienta **gratuita e independiente**, sin relación con BMW AG, hecha por
[MapManager](https://mapmanager.app).

### Cómo usarlo

El programa tiene una sola pantalla, con tres pasos:

<img src="docs/screenshots/es-crear-pack.png" alt="MapManager - PSdZData Extractor" width="720" />

| | |
|---|---|
| **1. Comprobar psdzdata** | El programa busca un psdzdata completo instalado en tu equipo (rutas habituales, o la que tú elijas) y comprueba que esté íntegro. | 
| **2. Adjuntar y comprobar el TAL** | Adjuntas el archivo TAL de la actualización. El programa comprueba que **todo** lo que pide esté disponible en tu psdzdata, con la versión exacta — si no coincide al 100%, no te deja continuar, para que nunca generes un pack incompleto. Un TAL que no pide instalar software tampoco permite crear el pack. |
| **3. Crear el pack** | Elige dónde guardarlo y pulsa "Crear PSdZData". El `.7z` resultante contiene una carpeta `psdzdata` lista para usar con E-Sys. |

<div align="center">
<img src="docs/screenshots/es-acerca-de.png" alt="Acerca de" width="720" />
</div>

> **Importante:** el TAL debe haberse generado en un equipo con la **misma versión** de psdzdata que
> el que vas a usar para crear el pack. El programa lo detecta y te avisa si no coincide.
>
> El pack **no es un psdzdata completo**: sirve para el TAL con el que se creó. De codificación (CAFD)
> solo incluye los archivos que ese TAL pide.

### Requisitos

- Windows 10 o 11 (64 bits).
- Un **psdzdata full** instalado en el equipo (de una instalación de ISTA o de E-Sys).

No hace falta instalar nada más: el programa incluye lo necesario para comprimir el pack.

### Idiomas

Español, English, Français, Русский, Deutsch, Italiano, Português y Polski.

### Descargas

Las versiones compiladas están en la sección **[Releases](releases)** de este repositorio. El
código fuente de este proyecto no se publica.

### Licencia

Software gratuito, con todos los derechos reservados — ver [LICENSE](LICENSE). Puedes usarlo y
compartirlo libremente tal cual se publica; no se permite modificarlo, descompilarlo ni redistribuirlo
con cambios.

### Más de MapManager

Codificación de BMW, diagnosis y diagnosis remota, activación de CarPlay / Android Auto, actualización
de mapas BMW y mucho más, en **[mapmanager.app](https://mapmanager.app)**.

¿Te ha ahorrado tiempo esta herramienta? Puedes
[invitarnos a un café](https://buy.stripe.com/5kQfZjdwp6nW0Rh0hv8ww03) — nunca es obligatorio.

---

## English

### What is this?

When E-Sys calculates a BMW software update, it generates a **TAL** file: the exact list of software
parts that need installing. Applying that update requires
**psdzdata**, and BMW's complete install is around 300&nbsp;GB.

**PSdZData Extractor** builds a custom psdzdata from a TAL: it reads what the TAL asks for, looks it up
in a full psdzdata already installed on your computer and creates a compressed file (`.7z`) with the
base folders needed to connect to the car plus the software for that TAL, keeping the original folder
structure.

A **free, independent** tool, not affiliated with BMW AG, made by [MapManager](https://mapmanager.app).

### How to use it

One screen, three steps: **check the installed psdzdata**, **attach and check the TAL** (it must match
your psdzdata 100%, by design — the tool refuses to build an incomplete pack), and **create the pack**.
A TAL with no software to install cannot be packed. The pack is not a complete psdzdata, and the only
coding (CAFD) files it carries are the ones the TAL asks for.

### Requirements

Windows 10/11 (64-bit) and a full psdzdata install already on the machine. Nothing else to install —
compression is bundled in.

### Languages

Spanish, English, French, Russian, German, Italian, Portuguese and Polish.

### Downloads

Compiled builds are published under **[Releases](releases)**. This project's source code is not published.

### License

Free software, all rights reserved — see [LICENSE](LICENSE). Free to use and share as published; no
modification, decompilation or redistribution with changes.

### More from MapManager

BMW coding, diagnostics and remote diagnostics, CarPlay / Android Auto activation, BMW map updates and
much more, at **[mapmanager.app](https://mapmanager.app)**.
