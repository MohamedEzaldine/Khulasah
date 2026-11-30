<p align="center">
  <img src="assets/hero.png" alt="Khulasah — turn PDFs, audio and video into clean Markdown, locally" width="100%">
</p>

<h1 align="center">Khulasah · خلاصة</h1>

<p align="center">
  <b>A free, 100% local Windows app that turns PDFs, audio and video into clean Markdown —<br>then, if you want, a summary and a cheat sheet. Nothing is uploaded.</b>
</p>

<p align="center">
  تطبيق مجاني لويندوز بيشتغل محلي بالكامل، بيحوّل ملفات PDF والصوت والفيديو إلى Markdown نضيف،<br>
  وبعدين (لو حبيت) ملخّص وCheat Sheet — كله على جهازك، ومن غير ما أي حاجة تطلع على النت.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4c6ef5?style=for-the-badge&logo=windows">
  <img alt="Price" src="https://img.shields.io/badge/Price-Free-16a06e?style=for-the-badge">
  <img alt="Privacy" src="https://img.shields.io/badge/100%25-Local%20%26%20Private-9775fa?style=for-the-badge">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️  Download Khulasah_Setup.exe</b></a>
</p>

---

## ✨ Features · المزايا

<p align="center">
  <img src="assets/features.png" alt="Khulasah features" width="100%">
</p>

| | Feature | التفاصيل |
|---|---|---|
| 📄 | **PDF → Markdown** | Papers & reports with equations, tables and headings preserved. Fast / Smart / Quality engines. تحويل الأبحاث مع الحفاظ على المعادلات والجداول. |
| 🎙️ | **Audio transcription** | NotebookLM overviews & voice notes in Egyptian Arabic + English, with timestamps. تفريغ الصوت بالمصري المخلوط بالإنجليزي. |
| 🎬 | **Video meetings** | Recorded meetings transcribed — audio extracted inside the app, **no ffmpeg install needed**. تفريغ الاجتماعات من غير أي برنامج خارجي. |
| 🧾 | **Summary + cheat sheet** | Any converted file → a structured summary and a compact cheat sheet (local AI). ملخّص وCheat Sheet محلي. |
| 🌐 | **Arabic / English UI** | Switch the whole interface (including right-to-left) any time. واجهة بلغتين مع دعم RTL. |
| 🔒 | **100% local & private** | Nothing is uploaded. No cloud, no API cost. محلي بالكامل، من غير أي تكلفة. |

---

## 🖼️ The app · شكل التطبيق

<p align="center">
  <img src="assets/screenshot-home.png" alt="Khulasah main screen" width="340">
</p>

---

## 📥 Install · التثبيت

1. Download **`Khulasah_Setup.exe`** from the [Releases page](../../releases/latest) (under **Assets**).
2. Run it. Windows SmartScreen may warn (unsigned app) → **More info** → **Run anyway**.
3. During setup the AI models download once (needs internet). After that the app works **offline**.

| | |
|---|---|
| OS | Windows 10 / 11, 64-bit |
| Internet | needed **once** during install (to download the AI models) |
| Python | **not needed** — everything is bundled |

> 🧠 **For summaries & cheat sheets**, install the free [Ollama](https://ollama.com) app and pull a model:
> `ollama pull qwen2.5:7b`. Transcription and PDF conversion work without it.

---

## 🛡️ "Windows protected your PC" (SmartScreen)

This appears because the app is new and not code-signed (signing needs a paid yearly certificate) — **not** because the file is harmful. Click **More info → Run anyway**. Download **only** from this repository's [Releases page](../../releases/latest).

ده تحذير طبيعي لأن التطبيق جديد ومش موقّع — مش معناه إنه مضر. دوس **More info** بعدين **Run anyway**.

---

## 🩺 Troubleshooting · حل المشاكل

| Problem | Fix |
|---|---|
| Installer seems frozen at the end | It's downloading the AI models — wait, it can take a few minutes |
| Transcription is slow | In **Settings**, pick a smaller speech model (`medium` / `small`) |
| Summary says "Ollama not running" | Install [Ollama](https://ollama.com), then try again |
| App log | `%APPDATA%\Khulasah\khulasah.log` |

**Uninstall:** *Settings → Apps → Installed apps → Khulasah → Uninstall.* Your converted Markdown files are not touched.

---

<p align="center"><b>Developed by Mohamed Ezaldine</b></p>
