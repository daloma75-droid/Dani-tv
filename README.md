# Dani TV

Proyecto Android TV inicial para Xiaomi TV Box S (2.ª generación).

## Incluye en esta primera base
- Interfaz horizontal con navegación mediante mando.
- Carga de listas M3U/M3U8 por URL.
- Conexión Xtream Codes para canales en directo.
- Reproducción mediante AndroidX Media3 / ExoPlayer.
- GitHub Actions para compilar y publicar el APK como artefacto.

## Compilar en GitHub
1. Crea un repositorio vacío llamado `Dani-TV`.
2. Sube el contenido de este proyecto a la rama `main`.
3. Abre la pestaña **Actions** y ejecuta **Build Dani TV APK** (o espera al push).
4. En la ejecución, descarga el artefacto `Dani-TV-debug`.
5. Extrae el ZIP e instala `app-debug.apk` en el TV Box.

## Compilar localmente
Requiere JDK 17 y Android SDK Platform 35:
`gradle assembleDebug`

## Importante
Esta es una primera versión técnica (MVP), no una aplicación terminada. Actualmente implementa listas M3U y canales en directo Xtream. La biblioteca VOD/series, EPG/XMLTV, favoritos persistentes, búsqueda, subtítulos avanzados, multi-view y control parental quedan para las siguientes iteraciones y pruebas reales en el TV Box.

No incluye listas, credenciales ni contenido audiovisual. Usa únicamente fuentes que tengas derecho a reproducir.

## Actualizaciones
El `applicationId` queda fijado en `com.danitv.player`. Para futuras versiones instalables encima de esta:
- No cambiar `applicationId`.
- Mantener la misma clave de firma.
- Incrementar `versionCode`.
- Para publicar una APK release firmada, guardar el keystore y sus contraseñas como GitHub Secrets. No regenerar la clave entre versiones.
