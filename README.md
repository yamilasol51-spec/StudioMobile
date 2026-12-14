StudioMobile

An unofficial mobile editor for Roblox Studio-compatible projects, for Android 10 or later. Early development.

Features
Touch 3D view: select, move, rotate, scale and pinch to zoom
Parts, models, explorer, properties and undo
Script, LocalScript and ModuleScript editing with line numbers and text search
Creator Store search using your own Open Cloud API key
Public experiences list by username
Export to .rbxlx
English, Spanish, Portuguese, French, German, Russian and Chinese
Not yet included

Account sign-in, publishing, play testing, syntax highlighting, autocomplete and multiple projects.

Status

The APK builds and its signature verifies. The editor logic has an automated test with a simulated Roblox API (t.js, which needs jsdom and a local three.js path, so edit it before running). It has not been verified on a physical device, and exports have not been verified in Roblox Studio.

Build (Ubuntu)
sh
sudo apt install aapt apksigner zipalign dalvik-exchange android-sdk-platform-23 default-jdk-headless

# Only if you do not have a signing key yet
keytool -genkeypair -keystore debug.jks -storepass android -keypass android \
  -alias sm -dname CN=StudioMobile -keyalg RSA -validity 10000

sh build.sh

This produces StudioMobile.apk, signed with a test key. Never commit your key: add *.jks to .gitignore. Use a private key with a strong password for real releases.

Your API key

The Toolbox needs a key with the creator-store-product:read permission only. It is sent to apis.roblox.com and stored in the app's private storage without extra encryption.

Third-party code

three.js, MIT license (see assets/LICENSE).

Disclaimer

StudioMobile is not affiliated with, sponsored by or endorsed by Roblox Corporation.
