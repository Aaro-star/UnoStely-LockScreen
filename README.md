# UnoStely Lock Screen

Pantalla de bloqueo estilo iPhone para Android, escrita en **Kotlin + Jetpack Compose**.

## Características

- Diseño inspirado en la pantalla de bloqueo de iOS (reloj grande, glassmorphism, notificaciones redondeadas)
- Autenticación biométrica real mediante `BiometricPrompt` (Face Unlock / huella del sistema)
- PIN personalizable (por defecto: `1234`)
- Indicador de batería
- Controles de música (UI lista)
- Notificaciones (UI + servicio listener opcional)
- Sin permiso de overlay
- Sin root
- Compatible con Android 8.0+ (minSdk 26), orientado a Android 15

## Limitaciones importantes (Android 15)

Esta aplicación **no puede reemplazar completamente** la pantalla de bloqueo oficial del sistema. Android no permite que una app normal intercepte o sustituya el Keyguard sin ser Device Owner, app de sistema o tener privilegios especiales del fabricante.

Lo que sí hace:
- Muestra una pantalla de bloqueo muy similar a iPhone cuando la abres
- Usa el reconocimiento facial/huella **oficial** de Android
- Tiene PIN de respaldo
- Se puede usar como acceso rápido / pantalla de bloqueo manual

## Cómo compilar

### Opción 1: Android Studio (recomendado)

1. Abre Android Studio
2. **File → Open** y selecciona esta carpeta
3. Espera a que Gradle sincronice
4. Conecta tu ZTE Blade A36 o usa un emulador
5. Pulsa **Run** (▶️)
6. Para generar APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**

### Opción 2: GitHub Actions

1. Sube este proyecto a un repositorio de GitHub
2. Ve a la pestaña **Actions**
3. Ejecuta el workflow **Build APK**
4. Descarga el artefacto generado

### Opción 3: Línea de comandos

```bash
./gradlew assembleDebug
```

El APK estará en: `app/build/outputs/apk/debug/app-debug.apk`

## PIN por defecto

```
1234
```

Cámbialo en Ajustes o en el código (`PinPad.kt`).

## Estructura del proyecto

```
UnoStelyLockScreen/
├── app/
│   ├── src/main/
│   │   ├── java/com/unostely/lockscreen/
│   │   │   ├── MainActivity.kt
│   │   │   ├── ui/
│   │   │   │   ├── screens/LockScreen.kt
│   │   │   │   ├── screens/SettingsActivity.kt
│   │   │   │   ├── components/
│   │   │   │   └── theme/
│   │   │   └── data/
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── .github/workflows/build.yml
└── README.md
```

## Próximas mejoras posibles

- Guardar PIN y preferencias con DataStore
- Selector real de wallpaper
- Integración completa con MediaSession para controles de música
- NotificationListener real conectado a la UI
- Animaciones más fluidas
- Soporte multi-idioma

---

Hecho con ❤️ para el ZTE Blade A36 (Android 15)


## Build note (repaired archive)

The GitHub Actions workflow uses Gradle 8.9 directly and no longer calls the
placeholder `gradlew` script included in the original archive. Push this project
to the repository root and run **Actions → Build UnoStely Lock Screen APK**.
The debug APK is published as a workflow artifact.

## Current prototype limitations

This source is an early UI prototype, not a finished secure replacement for
Android's system lock screen. Its PIN is currently a demo PIN in the UI code,
several controls/settings are placeholders, and notification forwarding is not
implemented yet. Android's own credential/biometric screen remains the trusted
security boundary; Shizuku cannot replace it or grant an app facial-authentication
access beyond Android's supported biometric APIs.
