# Khulasah — خلاصة 📄🎙️➡️💻

**A free Windows app that turns PDFs, audio and video into clean Markdown — then, if you want, a summary and a cheat sheet. Everything runs locally on your PC. Nothing is uploaded.**

تطبيق مجاني لويندوز بيحوّل ملفات PDF والصوت والفيديو إلى Markdown نضيف — وبعدين (لو حبيت) ملخّص وCheat Sheet. **كله بيشتغل محلي على جهازك، ومن غير ما أي حاجة تطلع على النت.**

---

## 📥 Download / التحميل

**[⬇️ Download the latest installer (Khulasah_Setup.exe)](../../releases/latest)**

Open the link, scroll to **Assets**, and click `Khulasah_Setup.exe`.

| | |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Internet | needed **once** during install, to download the AI models |
| Python | **not needed** — everything is bundled |

---

## ✨ What it does / بيعمل إيه

| Input / المدخل | Output / الناتج |
|---|---|
| **PDF** papers & reports | Markdown with equations, tables, headings |
| **Audio** (NotebookLM overviews, voice notes) | Transcript with timestamps — Egyptian Arabic + English |
| **Video** meetings | Transcript (audio extracted automatically) |
| any converted file | **Summary** + **Cheat sheet** (local AI) |

- 🌐 **Bilingual interface** — Arabic / English, switch any time.
- 🔒 **Fully local** — no file or text ever leaves your computer.
- 💸 **Free** — no subscription, no API cost.

---

## 🛠️ Install, step by step / التثبيت خطوة بخطوة

1. **Download** `Khulasah_Setup.exe` from the [Releases page](../../releases/latest).
2. **Run it.** Windows may show a blue *"Windows protected your PC"* warning (see below).
3. **Wait while the AI models download** during setup — a one-time step that needs internet.
4. Click **Finish** to launch Khulasah.

---

## 🛡️ "Windows protected your PC" (SmartScreen)

When you run the installer you may see:

> **Windows protected your PC** — Microsoft Defender SmartScreen prevented an unrecognised app from starting. Publisher: **Unknown publisher**

**To continue:** click **More info**, then **Run anyway**.

This does **not** mean the file is harmful. SmartScreen shows this for any program that is not code-signed (signing costs a yearly certificate) and is new / rarely downloaded. Many legitimate free tools show the same warning.

To be sure you have the genuine file, download **only** from this repository's [Releases page](../../releases/latest).

---

## 🩺 Troubleshooting / حل المشاكل

| Problem | What to do |
|---|---|
| Installer seems frozen at the end | It is downloading the AI models — wait, it can take several minutes |
| Transcription is slow | In Settings, pick a smaller speech model (medium / small) |
| Summary says "Ollama not running" | Install [Ollama](https://ollama.com), then it works |
| App log | `%APPDATA%\Khulasah\khulasah.log` |

**Uninstall:** *Settings → Apps → Installed apps → Khulasah → Uninstall.* Your converted Markdown files are not touched.

---

**Developed by Mohamed Ezaldine**
