# MH RAT — Full Source (GitHub Actions Ready)

## Structure

```
mh-rat/
├── .github/workflows/build-apk.yml   ← Auto APK build on push
├── android/                          ← Android client (YouTube disguise)
│   ├── gradlew                       ← Gradle wrapper (required)
│   ├── gradle/wrapper/
│   └── app/
└── server/                           ← Admin Panel (Termux ready)
```

## GitHub এ push করলে APK build হবে

1. নতুন repo বানাও (public বা private)
2. এই পুরো ফোল্ডার push করো (`.github` ফোল্ডার সহ)
3. Actions ট্যাবে গিয়ে workflow run দেখো
4. Artifact থেকে `mh-rat-apk` ডাউনলোড করো

**গুরুত্বপূর্ণ:** `.github` ফোল্ডার অবশ্যই root এ থাকতে হবে।  
`git add .github` দিয়ে add করো। GitHub UI তে folder upload করলে `.github` hide হতে পারে — CLI দিয়ে push করো।

```bash
git init
git add .
git commit -m "MH RAT full source"
git branch -M main
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

## Termux এ Admin Panel

```bash
pkg update && pkg install nodejs git -y
cd server
npm install
node server.js
```

Panel: `http://127.0.0.1:3000`

## Android Client

1. `RatService.kt` এ C2 URL বদলাও (তোমার server IP)
2. AES key client ও server একই রাখো
3. GitHub Actions থেকে APK নাও অথবা Android Studio তে build করো

## Local build (optional)

```bash
cd android
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```
