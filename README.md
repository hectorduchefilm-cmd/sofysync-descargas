<p align="center"><img src="imagenes/logo.png" alt="SofySync" width="460"></p>

<p align="center"><b>Sincronizá tus cámaras con el audio, en segundos.</b><br>
Creado por <b>HectorDucheFilm</b> · versión de prueba 0.1.0</p>

---

## ¿Qué es SofySync?

SofySync es una aplicación para **Mac y Windows** que sincroniza automáticamente varias
cámaras con la grabación de audio de un grabador externo (Zoom, Tascam, etc.), comparando el
sonido. Ideal para casamientos, eventos, entrevistas, recitales y cualquier rodaje con varias
cámaras y audio de línea.

Arrastrás las carpetas de cada cámara y la grabación de audio, tocás **Sincronizar**, y SofySync
te entrega la línea de tiempo lista para editar en **DaVinci Resolve** o **Premiere Pro**.

<p align="center"><img src="imagenes/linea-de-tiempo.png" alt="Línea de tiempo de SofySync" width="900"></p>

## Lo que hace

- **Sincronización por audio** con precisión de milisegundos, incluso con clips cortos, cámaras
  con el reloj mal configurado o el timecode desordenado.
- **Detecta y corrige la deriva** entre el reloj de la cámara y el del grabador en tomas largas.
- **Revisión visual:** lista de clips por cámara con su desfase y confianza (🟢 🟡 🔴), línea de
  tiempo con formas de onda y reproductor multicámara sincronizado.
- **Exportación ordenada:** una carpeta «Sincronizado por HectorDucheFilm» con la línea de tiempo
  y una carpeta por cámara y por grabador, **cada cámara con su color**. Las tomas largas van
  abajo y los inserts arriba, para que no se tapen.
  - **DaVinci Resolve:** bin `.drb` que se arrastra al Media Pool.
  - **Premiere Pro:** XML con carpetas y etiquetas de color (*Archivo › Importar*).
- **Funciona sin internet.** Tus archivos nunca salen de tu computadora.

## Descargar

Entrá a **[Descargas (última versión)](../../releases/latest)** y bajá el archivo para tu
computadora:

| Tu computadora | Archivo |
|---|---|
| Mac con chip Apple (M1, M2, M3, M4…) | `SofySync-…-mac-apple-silicon.dmg` |
| Mac con procesador Intel | `SofySync-…-mac-intel.dmg` |
| Windows 10 / 11 (64 bits) | `SofySync-…-windows-x64-instalador.exe` |

> ¿No sabés qué Mac tenés? Menú Apple › **Acerca de esta Mac**: si dice «Chip Apple M…» es
> Apple Silicon; si dice «Procesador Intel…», es Intel.

## Instalar

Como esta versión de prueba todavía no tiene la firma de Apple ni de Microsoft, la primera vez
hay que habilitarla. Está todo explicado paso a paso, con imágenes, en el
**[Instructivo (PDF)](Instructivo-SofySync.pdf)**. En resumen:

- **Mac:** abrí el `.dmg`, arrastrá SofySync a Aplicaciones y abrilo. Cuando macOS lo bloquee,
  andá a *Configuración del Sistema › Privacidad y seguridad* y tocá **Abrir igualmente**
  (una sola vez).
- **Windows:** abrí el instalador; en la pantalla azul de SmartScreen tocá **Más información ›
  Ejecutar de todas formas** y seguí los pasos (no hace falta ser administrador).

## Prueba gratis y códigos

<p align="center"><img src="imagenes/bienvenida.png" alt="Placa de bienvenida" width="560"></p>

Al abrir SofySync podés **probarlo gratis durante 3 días** completos. Para seguir usándolo,
ingresá tu **código de activación** («Tengo un código»). Esta versión beta funciona hasta el
**31 de enero de 2027**; cuando salga una versión nueva, la app te avisa.

## Requisitos

- **Mac:** macOS 12.3 Monterey o posterior (Apple Silicon o Intel).
- **Windows:** Windows 10 (versión 1809 o posterior) u 11, de 64 bits.
- **DaVinci Resolve:** «Exportar para DaVinci» requiere **DaVinci Resolve Studio** abierto, con
  *Preferencias › Sistema › General › Scripting externo* en **Local**.
- **Premiere Pro:** cualquier versión que importe XML de Final Cut Pro 7.

## Contacto

¿Querés tu código, tenés una consulta o encontraste un error?

- ✉️ **hectorduchefilm@gmail.com**
- 💬 **[WhatsApp](https://wa.me/5491168766468)**

---

<sub>SofySync es software de HectorDucheFilm. Todos los derechos reservados. Incluye
componentes de terceros (FFmpeg bajo LGPL, Qt bajo LGPL y otros): ver
[LICENCIAS-TERCEROS.txt](LICENCIAS-TERCEROS.txt). Este repositorio contiene sólo los
instaladores y la documentación.</sub>
