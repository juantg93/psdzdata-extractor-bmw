# Estado del proyecto — PSdZData Extractor

## Qué es

Programa WinUI 3 (identidad MapManager) que, a partir de un archivo TAL y un psdzdata full instalado
en el equipo, crea un pack de psdzdata reducido (comprimido en `.7z`) con justo lo necesario para esa
actualización de software BMW, sin necesitar el psdzdata completo (~300 GB) donde se use.

## Hecho (28 dic 2026)

- **Core** (`PSdZDataExtractor.Core`): lectura de TAL, comprobación y búsqueda en un psdzdata,
  detección entre varias instalaciones candidatas (sin ambigüedad), validación TAL×psdzdata, plan del
  pack, montaje por enlaces duros, compresión vía `7z.exe` con cancelación y limpieza del `.7z` a medio
  crear, configuración persistida. 49 pruebas xunit, todas en verde.
- Soporta las piezas en formato carpeta (`swe\<clase>\<clase>_<id>_<versión>\full\...`), bloquea TALs sin
  software y comprime con `-mx1` (antes `-mx5`). Publicado como release v1.0.0 (sustituye a las publicadas antes); comprobado en E-Sys (todas las SWE disponibles).
- Lógica **probada contra datos reales** de este equipo, incluido un caso real traído por el usuario
  (un TAL generado con solo la DME del coche, sobre un equipo con dos psdzdata válidos a la vez: reveló
  y permitió corregir el fallo de ambigüedad, ver [decisiones.md](decisiones.md)).
- **Interfaz** (`PSdZDataExtractor.App`): una sola página (sin panel lateral) con los 3 pasos, cada uno
  una fila compacta, más una barra de estado inferior (empresa, mensaje del proceso, idioma, "Acerca
  de" / "Volver"). Solo tema oscuro. "Acerca de" en dos tarjetas a todo el ancho. 8 idiomas. Ventana de
  tamaño fijo, todo visible sin desplazar. Compila sin avisos, publica como `.exe` único (~92 MB, 7-Zip
  incluido). `config.json`, el log y el idioma en `%LOCALAPPDATA%\MapManager PSdZData Extractor\`
  (ocultos, no ensucian la carpeta del `.exe`).
- **Progreso durante la compresión**: se confirmó (con un pack real de ~10.700 archivos) que 7z
  bufferiza toda su salida de texto hasta el final del proceso, así que no hay progreso real archivo a
  archivo que mostrar durante los varios minutos que dura comprimir; en su lugar se muestra el tiempo
  transcurrido ("Comprimiendo… (N s)"), y el botón "Crear PSdZData" se convierte en "Detener" mientras
  se comprime: al pulsarlo se cancela y se borra el `.7z` incompleto. Se intentó forzar una consola real
  (ConPTY) para que 7z sí volcara su indicador de progreso en vivo, pero no se consiguió una
  implementación fiable en el tiempo disponible (ver detalle en `docs/arquitectura.md`); queda abierto
  como posible mejora futura, no bloquea nada de lo demás.
- Capturas en `docs/screenshots/` (español e inglés) para la web y el README.
- `docs/` con índice y un tema por archivo; este archivo de estado.
- Repositorio público (`README.md`, `LICENSE`) listo para publicar en
  `https://github.com/juantg93/psdzdata-extractor-bmw`, sin el código fuente.

## Pendiente

- **Probar con E-Sys real** conectando (o con el simulador de FEM) un pack generado, para confirmar
  que ESYS detecta el software como completo y que `kiswb`/`mainseries` enteras permiten la pantalla
  de selección de modelo. Lo hace el usuario (tiene E-Sys y el hardware); ver `docs/arquitectura.md`.
- Progreso en vivo (archivo a archivo) durante la compresión: ver la nota de arriba; no es sencillo sin
  ConPTY, se dejó con el tiempo transcurrido como alternativa honesta.
- Manual de usuario (skill `creacion-manuales-mapmanager`).
- Este directorio de trabajo aún no es un repositorio git (`git init` pendiente).
- Revisar si el icono de la ventana/tarea (`Assets/icono.ico`, heredado de la plantilla) debe
  sustituirse por uno propio de este programa.

## Decisiones ya cerradas

Ver [decisiones.md](decisiones.md): no volver a preguntarlas.
