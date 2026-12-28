# El TAL y la estructura de un psdzdata

## Estructura de un psdzdata

- Raíz: `extLibs`, `kiswb`, `mainseries`, `mapping`, `security`, `temp`, `swe`, más un marcador `*.ver`
  (p. ej. `SDP 4.62.12.ver`; el número se extrae con una expresión regular, el nombre delante varía:
  "SDP", "PSdZData ... Lite", etc.).
- `swe\<clase>\` (`btld`, `swfl`, `swfk`, `cafd`, `ibad`, `blup`, `flup`, `flsl`, `fafp`, `gwtb`, `tlrt`)
  contiene el software. Nombre de archivo: `<clase>_<id>.<tipo>.<main>_<sub>_<patch>`, todo en minúsculas
  salvo la versión (numérica). Una misma entrega es un grupo de archivos con el mismo `<id>.<versión>`
  y distinta extensión (`.bin`, `.bsw`, `.xml`; en CAFD, `.caf`).
- Algunas piezas (generaciones recientes, en `btld`, `swfl`, `swfk`, `flsl`) no son archivos sueltos sino
  una **carpeta propia**: `swe\<clase>\<clase>_<id>_<main>_<sub>_<patch>\full\...`. Se copia entera,
  conservando las subcarpetas. Las dos formas conviven en la misma carpeta de clase.
- `kiswb` y `mainseries` se dividen por serie (`F020`, `G045`, ...); la lista de series de un lite y un full
  no tiene por qué coincidir.

## El "pack base"

Las carpetas `extLibs`, `kiswb`, `mainseries`, `mapping`, `security`, `temp` **copiadas enteras**, sin
filtrar por serie, son justo lo que E-Sys necesita para mostrar la pantalla de conexión con el coche.
No llevan nada de `swe\`: de ahí solo se copia lo que pide el TAL (incluidos sus CAFD, nunca el resto;
ver [decisiones.md](decisiones.md)).

## El TAL

XML con namespace `http://bmw.com/2005/psdz.data.tal`. Cada `talLine` (una ECU) contiene operaciones:

- **De software** (lo que hay que copiar): `blFlashTA`, `swDeployTA`, `cdDeployTA`, `ibaDeployTA`,
  `gatewayTableDeployTA`. El archivo a incluir sale del `sgbmid` de la propia TA: `processClass` + `id`
  (hex, en MAYÚSCULAS en el XML) + `mainVersion`/`subVersion`/`patchVersion`.
- **De hardware** (sin archivo): `hwInstallTA`, `hwDeinstallTA` (clases `HWEL`, `HWAP`...). Se ignoran.
- **Lo que ya hay en la ECU, no lo que falta instalar**: `expectedSGBMIDs`. No es una operación (no
  termina en "TA"), nunca se usa para decidir qué incluir en el pack.
- **Cualquier otra cosa terminada en "TA"** que el programa no reconozca se trata como "operación
  desconocida" y **bloquea** la creación del pack (mejor parar que arriesgarse a omitir software).

### Trampa ya encontrada

Comprobar que un nombre de elemento "termina en operación de software" **debe ser sensible a
mayúsculas** en el sufijo: `nombre.EndsWith("TA", StringComparison.Ordinal)`, nunca
`OrdinalIgnoreCase`. Un elemento real del TAL, `<backupData>`, termina en "ta" en minúsculas y con una
comparación insensible se confundía con una operación `*TA` desconocida, bloqueando TALs que en
realidad eran válidos al 100 %. Ver `LectorTal.cs` y la prueba
`UnElementoQueTerminaEnMinusculasNoSeConfundeConUnaOperacion`.

- `bauIStufe`, `mcdProjectName` o `vin` pueden venir vacíos: no uses estos campos para decidir nada,
  solo para mostrar información.
- La serie en `seqInfo@brv` puede ser una plataforma (p. ej. `S18A`) y no el nombre de una carpeta de
  `mainseries`: no sirve para filtrar nada (tampoco hace falta, porque `mainseries` se copia entera).
- El TAL debe haberse generado con la misma versión de psdzdata que la instalada en el equipo. Si un
  SGBMID existe pero con otra versión, se informa de ese desajuste (`VersionDistinta`), distinto de
  "no está" (`Faltante`).

## Dónde está cada cosa en el código

- `PSdZDataExtractor.Core/Tal/LectorTal.cs` — lee el XML y separa software / hardware / desconocido.
- `PSdZDataExtractor.Core/PsdzData/CarpetaPsdzData.cs` — comprueba el pack base y busca archivos de una pieza.
- `PSdZDataExtractor.Core/PsdzData/ValidadorTal.cs` — cruza TAL × psdzdata, pieza por pieza.
- `PSdZDataExtractor.Core/Empaquetado/GeneradorPlanPaquete.cs` — decide qué archivos van al pack.
