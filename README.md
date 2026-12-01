# Viaja Ya — Frontend

Sitio oficial de Viaja Ya: destinos, viajes y experiencias.

## Desarrollo

```bash
npm ci
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Build Android (APK)

Tras descargar los últimos cambios:

```bash
git pull
npm install
npm run build
npx cap sync android
cd android
.\gradlew.bat assembleDebug
```

El APK se genera en `android\app\build\outputs\apk\debug\app-debug.apk`.

## Build iOS (IPA)

Requiere macOS + Xcode. Tras descargar los últimos cambios:

```bash
git pull
npm install
npm run build
npx cap sync ios
npx cap open ios
```

Luego archivar/exportar el IPA desde Xcode. La configuración de `CapacitorHttp` ya está habilitada para evitar CORS en ambos.

## Stack

- Vue 3 + Vite + TypeScript
- Vue Router, vue-i18n
- Dominio: https://www.somosviajaya.com
