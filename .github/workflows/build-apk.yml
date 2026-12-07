name: Build APK Android (ScanLJK SD)

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-android-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install Capacitor & Generate Android Project
        run: |
          npm install
          npx cap add android

      - name: Konfigurasi Izin Kamera & Ikon Android
        run: |
          python3 - << 'EOF'
          import os, shutil

          manifest_path = "android/app/src/main/AndroidManifest.xml"
          with open(manifest_path, "r", encoding="utf-8") as f:
              manifest = f.read()

          camera_perms = '''    <uses-permission android:name="android.permission.CAMERA" />
              <uses-feature android:name="android.hardware.camera" android:required="false" />
          '''
          if "android.permission.CAMERA" not in manifest:
              manifest = manifest.replace("<application", camera_perms + "\n    <application", 1)
              with open(manifest_path, "w", encoding="utf-8") as f:
                  f.write(manifest)

          main_act = "android/app/src/main/java/id/sch/scanljk/sd/MainActivity.java"
          if os.path.exists(main_act):
              java_code = '''package id.sch.scanljk.sd;

          import android.Manifest;
          import android.content.pm.PackageManager;
          import android.os.Bundle;
          import androidx.core.app.ActivityCompat;
          import androidx.core.content.ContextCompat;
          import com.getcapacitor.BridgeActivity;

          public class MainActivity extends BridgeActivity {
              @Override
              public void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
                          != PackageManager.PERMISSION_GRANTED) {
                      ActivityCompat.requestPermissions(this,
                              new String[]{Manifest.permission.CAMERA}, 1001);
                  }
              }
          }
          '''
              with open(main_act, "w", encoding="utf-8") as f:
                  f.write(java_code)

          res_dir = "android/app/src/main/res"
          for folder in ["mipmap-mdpi", "mipmap-hdpi", "mipmap-xhdpi", "mipmap-xxhdpi", "mipmap-xxxhdpi"]:
              target = os.path.join(res_dir, folder)
              if os.path.exists(target):
                  shutil.copy("www/icon-512.png", os.path.join(target, "ic_launcher.png"))
                  shutil.copy("www/icon-512.png", os.path.join(target, "ic_launcher_round.png"))
          EOF
          npx cap sync android

      - name: Compile Debug APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Rename & Upload APK
        run: |
          mkdir -p release
          cp android/app/build/outputs/apk/debug/app-debug.apk release/ScanLJK-SD.apk

      - name: Upload ScanLJK-SD.apk
        uses: actions/upload-artifact@v4
        with:
          name: ScanLJK-SD-APK
          path: release/ScanLJK-SD.apk
