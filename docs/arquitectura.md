# Arquitectura

## Proyectos

```
src/PSdZDataExtractor.Core/   lógica sin interfaz (net10.0): TAL, psdzdata, validación, empaquetado
src/PSdZDataExtractor.App/    interfaz WinUI 3 (identidad MapManager, skill mapmanager-ui)
tests/PSdZDataExtractor.Core.Tests/   xunit sobre el Core
```

## ¿Por qué no Rust?

Se valoró para el motor de copia/compresión, pero el cuello de botella real es la **lectura de los
archivos para comprimirlos**, no el lenguaje: `kiswb` + `mainseries` ocupan ~8,5 GB y hay que leerlos
enteros sí o sí. 7-Zip (el `7z.exe`/`7z.dll` oficiales, LGPL, que viajan con la app en
`App/Herramientas/7zip/`) ya es código nativo multi-hilo altamente optimizado: escribir un
compresor propio en Rust no mejoraría esa parte. Lo único que sí se puede evitar es **duplicar los
archivos en disco antes de comprimir**, y para eso basta con C# normal:

- `EnsambladorPack` monta, en una carpeta temporal, la estructura `psdzdata\...` a comprimir usando
  **enlaces duros** (`CreateHardLinkW`) en vez de copiar: con archivos de varios GB no hace falta
  duplicar su contenido, solo crear una entrada de directorio nueva que apunta al mismo dato. Si el
  enlace duro falla (por ejemplo, origen y destino en discos distintos), se copia el archivo como
  alternativa.
- `Generador7z` lanza `7z.exe` como proceso externo (`a -t7z -mx1 -bb1 -bd`) sobre esa carpeta ya
  montada. `-bb1` hace que 7z imprima una línea `+ ruta\relativa` por cada archivo que añade (formato
  comprobado contra el `7z.exe` real incluido, versión 26.02); se parsea esa línea para dar progreso
  archivo a archivo (`ProgresoCompresion`), con el total ya conocido de antemano (no se intenta leer de
  la salida de texto de 7z, frágil entre versiones). `-bd` quita el indicador de porcentaje de 7z (son
  actualizaciones de la misma línea con `\r`, no líneas nuevas, y estorban al leer línea a línea).

Con esto, todo el programa es C# normal (WinUI 3 + lógica), sin mezclar lenguajes ni runtimes.
Comprobado con datos reales: el TAL `G021` (psdzdata 4.62.12 completo, carpetas base incluidas) tardó
~6,5 minutos en generar un pack de ~1 GB.

### Límite real del progreso durante la compresión

Comprobado con el `7z.exe` real incluido (versión 26.02) y un pack real de ~10.700 archivos
(instrumentando `Generador7z` para registrar cada línea recibida): **7z bufferiza toda su salida de
texto cuando se redirige** (no es una consola de verdad) y no la vuelca hasta que el proceso está a
punto de terminar — las líneas `+ archivo` de `-bb1` llegan todas de golpe, en el mismo segundo que
"Everything is Ok", no progresivamente mientras comprime. Esto se probó de tres formas antes de
aceptarlo como límite real:

1. **`-bsp1`** (el indicador de porcentaje de 7z, pensado para wrappers): ni una sola actualización
   llegó, ni redirigiendo a archivo ni leyendo el flujo en crudo carácter a carácter (el `\r` que usa
   para repintar la misma línea tampoco ayuda: `Process.BeginOutputReadLine` solo corta por `\n`).
2. **ConPTY** (forzar una consola real de Windows con `CreatePseudoConsole`, para que 7z "crea" que
   tiene una consola de verdad delante): se implementó un prototipo con los P/Invoke necesarios, pero el
   proceso hijo seguía heredando la consola ambiente en vez de la pseudo-consola (bug no resuelto a
   tiempo); descartado por el riesgo de enviar una implementación nativa a medio depurar.
3. **Trocear la compresión en varias llamadas a `7z a`** sobre el mismo `.7z` (una por lote de
   archivos, progreso real entre lotes): funciona, pero sin un único bloque "solid" para todo el pack
   la compresión tardó **~3 veces más** (probado: 37 s → 101 s en un mismo subconjunto) — inaceptable.

Por eso la interfaz muestra el **tiempo transcurrido** ("Comprimiendo… (N s)") mientras no llega ningún
progreso real, en vez de un contador de archivos falso: ver "Cancelar y progreso" más abajo.

## Cancelar y progreso (PaginaProceso)

- Mientras se comprime, un `PeriodicTimer` (cada 1 s) actualiza la barra de estado con el tiempo
  transcurrido, salvo que haya llegado un progreso real de `Generador7z` hace menos de 1,5 s (para no
  pisarlo si alguna vez sí llega a tiempo, en packs pequeños y rápidos).
- El botón "Crear PSdZData" se convierte en **"Detener"** (mismo botón, mismo `Click`, comprueba si hay
  una creación en curso) mientras se crea el pack; el resto de la interfaz se bloquea **excepto** ese
  botón (por eso el bloqueo no deshabilita todo `ContenedorPaso3`, que lo contendría: se deshabilita
  "Elegir carpeta" por separado).
- Detener cancela el `CancellationToken` que ya viajaba hasta `Generador7z` (mata el proceso de 7z) y
  `CreadorPack` borra el `.7z` a medio crear (con reintentos cortos: el proceso recién matado puede
  tardar un instante en soltar el archivo).

## 7-Zip incluido

`7z.exe` + `7z.dll` (LGPL, de la distribución oficial de Igor Pavlov) viajan dentro del `.exe` único
publicado, en `Herramientas/7zip/`. El programa nunca depende de que el usuario tenga 7-Zip instalado.
`License.txt` se incluye junto a los binarios.

## Formato y nombre del pack

- Comprimido `.7z`, compresión rápida (`-mx1`). Medido sobre las carpetas base del 4.62.12 (~9 GB,
  i7-10750H, 28 dic 2026):

  | Formato | Tiempo | Tamaño |
  |---|---|---|
  | **7z `-mx1`** | **51 s** | **1,38 GB** |
  | 7z `-mx3` | 68 s | 1,37 GB |
  | 7z `-mx5` | 305 s | 1,06 GB |
  | zip `-mx1` | 79 s | 2,01 GB |
  | zip `-mx5` | 620 s | 1,73 GB |
- Nombre fijo (sin pedir datos al usuario): `MapManager_PSdZDataExtractor_v<versión psdzdata>.7z`
  (`NombrePack.cs`). La versión sale del `*.ver` del psdzdata de origen.
- Dentro, junto a la carpeta `psdzdata\`, un `.txt` (`TextoAcompanante.cs`) con la versión de psdzdata
  incluida y los datos de MapManager, bilingüe (ES/EN).

## Interfaz (WinUI 3)

- Construida sobre la plantilla de la skill `mapmanager-ui` (paleta, barra de título propia, estilos
  `Tarjeta`/`EtiquetaSeccion`/etc.), pero **sin su panel lateral** (`NavigationView`): el usuario pidió
  quitarlo por no aportar nada con solo dos destinos. En su lugar, una **barra de estado inferior**
  (`MainWindow.xaml`, fila de 40px) con: nombre de empresa a la izquierda, el mensaje de estado del
  proceso en el centro (`EstadoBarra`), e idioma + "Acerca de" a la derecha. El contenido central es un
  `Frame` que solo navega entre `PaginaProceso` y `AcercaDePage` (el botón "Acerca de" se convierte en
  "Volver" mientras se está en esa página).
- **Solo tema oscuro** (el usuario lo pidió explícitamente): nada de `ThemeDictionaries` con Light/Dark,
  un único juego de colores en `App.xaml` y `Raiz.RequestedTheme = ElementTheme.Dark` forzado en
  `MainWindow`, para que también los `ThemeResource` del sistema (`CardBackgroundFillColorDefaultBrush`,
  etc.) usen su variante oscura pase lo que pase en el tema de Windows.
- **Ventana de tamaño fijo** (`IsResizable = false`, 980×500), como los proyectos 8 y 10. `PaginaProceso`
  no lleva `ScrollViewer`: los tres pasos, cada uno una sola fila compacta (título+valor a la izquierda,
  botones a la derecha), caben enteros sin desplazar nada. Los mensajes de resultado (éxito, error,
  progreso) **no** van en la página: se centralizan en la barra de estado inferior (`EstadoBarra`,
  servicio estático con un evento que pinta `MainWindow`), así cada paso no necesita su propio `InfoBar`.
- Los pasos 2 y 3 se deshabilitan envolviendo su `Border` en un **`ContentControl`** (no
  `Grid`/`StackPanel`: en WinUI 3 `IsEnabled` solo existe en `Control`, no en `Panel`; usar un `Grid`
  como contenedor con `IsEnabled` no compila — trampa nueva, no estaba en la skill).
- **8 idiomas** (ES, EN, FR, RU, DE, IT, PT, PL): la skill asume un botón que alterna entre 2, aquí el
  botón de idioma abre un `MenuFlyout` construido en código con los 8, cada uno mostrando su propio
  nombre en su propio idioma (`idioma.nombre.propio`).
- `AcercaDePage`: dos tarjetas lado a lado a todo el ancho (marca+autor / servicios+donación), sin
  `ScrollViewer`: con una sola columna centrada (`MaxWidth`) sobraba hueco a los lados y a la vez
  obligaba a desplazar hacia abajo. `TarjetaDonacion` dejó de tener su propio `Border`/marco porque
  ahora siempre se usa anidada dentro de otra tarjeta.
- `config.json`, el log y el idioma viven todos en `%LOCALAPPDATA%\MapManager PSdZData Extractor\`
  (`Rutas.CarpetaDatos`), ocultos: no ensucian la carpeta donde el usuario tenga el `.exe` (p. ej. el
  Escritorio). `config.json` guarda la última ruta de psdzdata elegida y la de destino del pack
  (`ConfiguracionApp` / `ServicioConfiguracion`, en el Core para que sea comprobable sin interfaz).

## Verificación

`scripts/capturar.ps1` de la skill `mapmanager-ui` se usó para comprobar visualmente la interfaz en
los dos temas y en español/inglés. Se le corrigió un fallo propio de la skill (no de este proyecto):
`Start-Process -ArgumentList $null` falla si no se pasan argumentos a la app; ahora solo se pasa
`-ArgumentList` cuando `$ArgumentosApp` tiene elementos. El fix queda en la skill, no solo aquí.

Para comprobar un paso que abre un selector de archivos/carpetas (bloquea la automatización con un
diálogo nativo), se fija el idioma a mano escribiendo `%LOCALAPPDATA%\MapManager PSdZData
Extractor\idioma.txt` antes de lanzar la app, en vez de intentar pulsar el menú de idioma por UI
Automation.
