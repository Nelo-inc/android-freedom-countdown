# Android Freedom Countdown (APK Builder)

Acest pachet conține fișierul HTML original (`www/index.html`), iconița Android modernă generată din cod (`resources/icon.svg`, `resources/icon.png` + toate densitatile `android-icons/mipmap-*`) și un workflow **GitHub Actions** (Capacitor) care compilează automat un fișier **APK** (`app-debug.apk`).

## Ce include
- **Nume aplicație:** `Android freedom countdown`
- **Iconiță custom:** roboțel Android modern/minimalist în culorile aplicației (`#2230F5`, `#0B1033`, `#FFD23F`), aplicată automat pe toate densitatile Android (`mdpi` → `xxxhdpi`).

## Cum îl folosești pe GitHub
1. Creează un repository nou pe GitHub (ex. `android-freedom-countdown`).
2. Încarcă conținutul arhivei `.zip` în root-ul repository-ului (pe branch-ul `main`).
3. Mergi la tab-ul **Actions** și rulează workflow-ul **Build Android APK** (sau așteaptă să pornească automat la push).
4. După finalizare, descarcă `android-freedom-countdown-apk` din secțiunea **Artifacts**, unde vei găsi `app-debug.apk`.
