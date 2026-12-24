# 🎤 Teleprompter Vocal RO

Un teleprompter **gratuit pentru Android**, în limba română și maghiară, care **derulează textul după vocea ta**. Îl deschizi în browser, îl instalezi pe ecranul principal și citești — textul te urmărește și se oprește când faci pauză.

**👉 Aplicația live: https://iostar.github.io/teleprompter-ro/**

**📦 APK pentru Android: [descarcă teleprompter-vocal-ro.apk](https://github.com/iostar/teleprompter-ro/releases/latest/download/teleprompter-vocal-ro.apk)**

> *A free, voice-driven teleprompter for Android, in Romanian and Hungarian. Open it in the browser, add it to your home screen, and the text follows your voice as you read.*

Fără reclame, fără cont, fără abonament. E o aplicație web (PWA): se instalează ca o aplicație obișnuită și pornește și offline (modul Automat).

---

## ✨ Funcții

- 🎙️ **Derulare după voce (română și maghiară)** — textul urmărește ce citești, evidențiază cuvântul curent și se oprește când faci pauză. Funcționează robust chiar și fără diacritice perfecte și sare peste porțiuni dacă citești mai departe.
- ⏯️ **Mod Automat** — derulare cu viteză reglabilă (merge și offline).
- 🖐️ **Derulare cu degetul** — tragi oricând pe ecran ca să revii la ce s-a sărit; atingi un cuvânt și citirea continuă de acolo.
- 📚 **Bibliotecă de texte** — salvezi, încarci și ștergi mai multe scenarii, direct pe telefon.
- ⏱️ **Cronometru + durată țintă** — alegi, de ex., `1:00`; bara de sus devine galbenă la 80% și roșie când depășești. Vezi și timpul estimat de citire al textului.
- 🎥 **Filmare video** — te filmezi cu camera frontală sau din spate în timp ce citești; textul nu apare în clip. În timpul filmării, la „După voce”, textul curge cât vorbești și se oprește la pauză (fără urmărire cuvânt cu cuvânt).
- 🔤 **Text centrat** (opțional) și recunoaștere în **română sau maghiară**.
- 🪞 **Oglindire** (pentru sticlă de teleprompter), **mărime text** reglabilă, **ecran mereu aprins**.
- 🎧 **Selector de microfon** cu test de nivel live.

## 📲 Instalare (Android)

**Varianta A — direct din browser (recomandat):**

1. Deschide linkul în **Chrome**: https://iostar.github.io/teleprompter-ro/
2. Meniul **⋮ → Adaugă pe ecranul principal** (sau „Instalează aplicația").
3. Deschide aplicația, scrie sau lipește textul, apasă **▶ Pornește** și permite accesul la microfon.

**Varianta B — fișier APK:**

Descarcă APK-ul din [ultima versiune](https://github.com/iostar/teleprompter-ro/releases/latest/download/teleprompter-vocal-ro.apk), deschide-l pe telefon și permite „instalarea din surse necunoscute". APK-ul rulează în motorul Chrome, deci recunoașterea vocală funcționează la fel ca varianta online. Vezi toate versiunile în [Releases](https://github.com/iostar/teleprompter-ro/releases).

Pentru recunoaștere, descarcă în telefon limba în care citești:
**Setări → Google → Voce → Limbi → Română** sau **Magyar**.

## ⚠️ Limitări

- **Doar pentru Android.** Pe desktop recunoașterea vocală poate să nu pornească (depinde de browser și sistem).
- **Recunoașterea vocală are nevoie de internet** — folosește motorul de recunoaștere al telefonului. Modul Automat merge offline.
- Motorul browserului (Web Speech API) folosește **microfonul implicit** al sistemului; pe Android, implicitul funcționează bine.
- Unele telefoane nu permit microfonul și camera active în același timp.

## 🛠️ Tehnologii

HTML / CSS / JavaScript simplu, **fără dependențe**. PWA (manifest + service worker) peste **Web Speech API** (`SpeechRecognition`, limbile `ro-RO` și `hu-HU`). Totul rulează în browser — nimic nu este trimis către vreun server propriu.

## 📂 Structură

| Fișier | Rol |
|---|---|
| `index.html` | Toată aplicația (interfață + logică, inline) |
| `sw.js` | Service worker (funcționare offline) |
| `manifest.webmanifest` | Manifest PWA (instalare pe ecranul principal) |
| `icon-192.png` / `icon-512.png` | Iconițele aplicației |

## 📄 Licență

[MIT](LICENSE) © iostar — gratuit de folosit, modificat și distribuit, cu păstrarea mențiunii de copyright.
