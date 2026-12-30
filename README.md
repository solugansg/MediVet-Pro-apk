# MediVet Pro — Distribución de APK (SoluGAN SG)

Repositorio exclusivo para distribución oficial de binarios Android (`.apk`) de **MediVet Pro** (`com.solugansg.medivetpro`).

- **Código fuente:** `https://github.com/solugansg/MediVet-Pro`
- **Modelo comercial:** Gratuita para siempre (sin suscripciones, con posible publicidad/patrocinios futuros).
- **Regla de publicación (§25.7):** solo se publican binarios oficiales generados con **`shorebird release android --artifact=apk`** (firmados con keystore de producción y acompañados de `release_version.json`). Prohibido subir APKs `debug` o manuales sin Shorebird.

## Estado actual
- Repositorio vinculado y listo.
- Pendiente del primer release oficial tras vincular **Firebase (`google-services.json` + `lib/firebase_options.dart`)**, **`shorebird init`** y **Keystore de producción**.
