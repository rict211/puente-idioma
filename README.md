# Puente 🌉

<img src="assets/icono-vista.png" width="128" alt="Icono de Puente">


App para hispanohablantes que quieren aprender **inglés** o **árabe**: tarjetas con dibujos, audio, ejercicios y corrección al momento.

## Descargar el APK

1. Entra en la sección **Releases** de este repositorio (a la derecha, en la página principal).
2. Descarga **Puente.apk** desde tu teléfono Android.
3. Ábrelo y, si el teléfono lo pide, permite «Instalar apps de fuentes desconocidas».

Cada vez que se sube un cambio a `main`, GitHub Actions genera un APK nuevo automáticamente.

## Estructura

- `www/` — la app (HTML, CSS, JavaScript y audios en `www/a/`).
- `capacitor.config.json` — configuración de Capacitor, que envuelve la app web como app Android.
- `.github/workflows/apk.yml` — compila el APK y lo publica en Releases.
