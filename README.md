# GlowApp — Actualizaciones

Repositorio oficial de distribución y control de versiones de **GlowApp** (Android).

Aquí **no** se aloja código fuente ni claves de API; este repositorio se usa únicamente para publicar los lanzamientos (`Releases`) y permitir que la app verifique e instale nuevas versiones de forma segura.

## Descargar última versión

* **Instalador Android (APK):** [Descargar glowapp.apk](https://github.com/rcercharorozco-alt/GlowApp-Updates/releases/latest/download/glowapp.apk)
* **Manifiesto de actualización (`latest.json`):** [Ver latest.json](https://github.com/rcercharorozco-alt/GlowApp-Updates/releases/latest/download/latest.json)

## Requisitos

* **Sistema operativo:** Android 8.0 (API 26) o superior.
* **Instalación:** Al descargar por primera vez, Android pedirá autorizar la instalación de aplicaciones de fuentes desconocidas.
* **Actualizaciones:** La app conserva todos tus datos locales (perfil, peso, historial morfológico, hábitos y registros de gym) siempre que se actualice sobre la versión instalada.

## Nota de privacidad y uso

* GlowApp funciona bajo un enfoque *local-first*: tus registros y configuraciones se almacenan en tu propio dispositivo.
* La app ofrece orientación educativa, estética y de bienestar; **no** reemplaza el diagnóstico ni el seguimiento médico o nutricional profesional.

## Cómo publicar una nueva versión (uso interno)

1. Compilar el APK firmado con el mismo `applicationId` y *keystore* (`app/build.gradle.kts`).
2. Incrementar `versionCode` y actualizar `versionName`.
3. Calcular el hash SHA-256 del archivo:
   ```powershell
   Get-FileHash .\glowapp.apk -Algorithm SHA256
# GlowApp