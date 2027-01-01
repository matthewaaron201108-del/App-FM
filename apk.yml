name: Build APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: 22

      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 21

      # Proyek asli tidak diubah: semuanya dirakit di folder terpisah
      - name: Siapkan proyek Capacitor
        run: |
          mkdir -p build/www
          cp -r index.html css js build/www/
          cd build
          npm init -y
          npm install @capacitor/core@8 @capacitor/android@8
          npm install -D @capacitor/cli@8
          npx cap init "XVR Football Manager" com.xvr.footballmanager --web-dir www
          npx cap add android
          npx cap sync android

      - name: Build APK
        run: |
          cd build/android
          chmod +x gradlew
          ./gradlew assembleDebug

      - uses: actions/upload-artifact@v6
        with:
          name: xvr-fm-apk
          path: build/android/app/build/outputs/apk/debug/app-debug.apk
