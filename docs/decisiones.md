# Decisiones cerradas con el usuario

No reabrir estas sin que el usuario lo pida.

| Decisión | Por qué |
|---|---|
| Entrada: solo el TAL (no un SVT target) | El TAL ya distingue "a flashear" (`swDeployTA`/etc.) de "ya instalado" (`expectedSGBMIDs`); un SVT describe el coche entero y en los ejemplos reales traía piezas que no estaban en el psdzdata full sin que fuera un error — el programa no podría distinguir eso de un problema real. |
| CAFD: solo los que pide el TAL, nunca todos | El objetivo del pack es llevar lo justo para la actualización; codificar es una tarea aparte. |
| `kiswb` y `mainseries`: carpeta entera, sin filtrar por serie/FA | Evita pedir el FA del coche (un paso más) a cambio de que el pack pese algo más (~8,5 GB antes de comprimir). |
| Un TAL sin software que instalar (p. ej. solo `hwDeinstallTA`) bloquea la creación | Caso real: generaba un pack sin `swe` y parecía correcto. |
| Si el TAL no coincide al 100 % con el psdzdata: bloquear, no avisar y dejar continuar | Un pack incompleto hace que E-Sys diga que faltan archivos de software: mejor no generarlo. |
| Nombre del pack fijo: `MapManager_PSdZDataExtractor_v<versión>.7z` | El usuario no debe teclear a mano la serie/VIN; ya van en el TAL si hace falta. |
| 7z, compresión rápida (`-mx1`, no zip); nada de Rust para el motor | Ver [arquitectura.md](arquitectura.md). |
| Nada de AOT ni ofuscadores tipo BLA | BLA (el proyecto "Blind LLM Agents") ya se ha visto usado para envolver malware real (caso KREMLIN, SentinelOne); integrarlo sería el riesgo que el usuario quiere evitar (que un antivirus marque el programa). Licencia: freeware normal, sin intentar dificultar el análisis del binario. |
| Ventana de tamaño fijo, sin pasos de asistente | Todo el proceso (3 pasos) en una sola pantalla, sin necesitar desplazarla, como los proyectos 8 y 10. |
| Idiomas: ES, EN, FR, RU, DE, IT, PT, PL | Lo pedido (ES/EN/FR/RU) más una ampliación razonable. |
| Repositorio público sin el código fuente | Solo se suben README, docs y releases; licencia "todos los derechos reservados" (ver `LICENSE`) que impide modificar/descompilar/redistribuir con cambios. |
| Sin panel lateral; solo tema oscuro; barra de estado inferior (empresa, mensajes, idioma, Acerca de) | El panel lateral no aportaba nada con solo dos destinos; una sola barra de estado centraliza los mensajes de los 3 pasos sin un `InfoBar` en cada uno. |
| Si hay dos (o más) psdzdata completos y válidos a la vez: no elegir ninguno automáticamente, avisar y pedir elegir uno | Encontrado con un caso real del usuario: un TAL generado contra el psdzdata full de Program Files fallaba porque el programa cogía sin avisar el psdzdata lite de referencia de `C:\Data\psdzdata` (también válido en cuanto a carpetas base) por ser el primero de la lista. Ver `DetectorPsdzData` en el Core. |
| Progreso de compresión: tiempo transcurrido, no archivo a archivo en vivo | Comprobado con un pack real (~10.700 archivos): 7z bufferiza toda su salida de texto hasta que el proceso está a punto de terminar, así que no hay forma fiable de leerla en vivo sin una consola de verdad (ConPTY), que se intentó y no salió lo bastante fiable a tiempo. El botón "Crear PSdZData" se convierte en "Detener" durante la compresión (cancela y borra el `.7z` incompleto). |
