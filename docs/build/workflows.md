name: Build APK
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      V: 4.7.2
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Get Godot and plugin
        run: |
          unzip -q 6yan67.zip
          B=https://github.com/godotengine/godot/releases/download/$V-stable
          wget -q $B/Godot_v$V-stable_linux.x86_64.zip $B/Godot_v$V-stable_export_templates.tpz
          unzip -q Godot_v$V-stable_linux.x86_64.zip
          mkdir -p ~/.local/share/godot/export_templates
          unzip -q Godot_v$V-stable_export_templates.tpz
          mv templates ~/.local/share/godot/export_templates/$V.stable
          wget -q https://github.com/GodotVR/godot_openxr_vendors/releases/download/5.2.1-stable/godotopenxrvendorsaddon.zip
          unzip -q godotopenxrvendorsaddon.zip -d vendors
          cp -r vendors/asset/addons 6yan67/
      - name: Configure Android
        run: |
          keytool -genkeypair -keystore $HOME/debug.keystore -storepass android -keypass android -alias androiddebugkey -keyalg RSA -validity 10000 -dname "CN=Debug"
          mkdir -p ~/.config/godot
          cat > ~/.config/godot/editor_settings-4.7.tres <<EOT
          [gd_resource type="EditorSettings" format=3]

          [resource]
          export/android/android_sdk_path = "$ANDROID_HOME"
          export/android/java_sdk_path = "$JAVA_HOME"
          export/android/debug_keystore = "$HOME/debug.keystore"
          export/android/debug_keystore_user = "androiddebugkey"
          export/android/debug_keystore_pass = "android"
          EOT
      - name: Export
        run: |
          G=$PWD/Godot_v$V-stable_linux.x86_64
          cd 6yan67
          $G --headless --import || true
          $G --headless --install-android-build-template --export-debug Quest ../6yan67.apk || true
          test -f ../6yan67.apk
      - uses: actions/upload-artifact@v4
        with:
          name: 6yan67-apk
          path: 6yan67.apk
