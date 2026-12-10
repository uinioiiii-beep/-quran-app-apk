name: Build APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Setup Java
        uses: actions/setup-java@v5
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Prepare web assets
        run: |
          mkdir -p www
          cp -r *.html *.js *.json www/ 2>/dev/null || true
          if [ -d "Designing the Quranic Rose application" ]; then
            cp -r "Designing the Quranic Rose application" www/
          fi
          if [ ! -f "www/index.html" ]; then
            if [ -f "www/Main.dc.html" ]; then
              cp www/Main.dc.html www/index.html
            else
              cat << 'EOF' > www/index.html
          <!doctype html>
          <html lang="ar" dir="rtl">
          <head>
            <meta charset="utf-8" />
            <meta name="viewport" content="width=device-width, initial-scale=1" />
            <title>تطبيق الورد القرآني</title>
            <style>
              body { font-family: system-ui, sans-serif; margin: 0; padding: 24px; background: #0f172a; color: #f8fafc; line-height: 1.7; }
              .card { max-width: 640px; margin: 24px auto; background: #1e293b; border-radius: 14px; padding: 20px; }
              a { display: block; margin: 10px 0; padding: 12px 16px; background: #0ea5e9; color: #fff; text-decoration: none; border-radius: 10px; font-weight: bold; }
            </style>
          </head>
          <body>
            <div class="card">
              <h2>الورد القرآني — شاشات التصميم</h2>
              <p>اختر الشاشة التي تريد معاينتها داخل التطبيق:</p>
              <a href="./Main.dc.html">الشاشة الرئيسية (Main.dc.html)</a>
              <a href="./Setup.dc.html">شاشة الإعداد (Setup.dc.html)</a>
              <a href="./Lock.dc.html">شاشة القفل (Lock.dc.html)</a>
              <a href="./Done.dc.html">شاشة الإتمام (Done.dc.html)</a>
            </div>
          </body>
          </html>
          EOF
            fi
          fi

      - name: Initialize Capacitor Android project
        run: |
          npm init -y
          npm install @capacitor/core @capacitor/cli @capacitor/android
          npx cap init "Al-Wird Al-Qurani" "com.quran.wirdapp" --web-dir www
          npx cap add android

      - name: Sync web assets to Android
        run: |
          npx cap sync android

      - name: Build Debug APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: quran-wird-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
