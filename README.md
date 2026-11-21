# PDFmark 📄➡️💻

A free Windows desktop app for researchers and academics that converts scientific papers (PDF) into clean, high-fidelity Markdown — preserving math (LaTeX), complex tables, and column layout.

<p align="center">
  <img src="screenshots/home.png" width="45%" alt="PDFmark — file queue screen">
  &nbsp;&nbsp;
  <img src="screenshots/done.png" width="45%" alt="PDFmark — conversion complete screen">
</p>

---

## 📥 Download

**[⬇️ Download the latest installer (PDFmark_Setup.exe)](../../releases/latest)**

Open the link, scroll to **Assets**, and click `PDFmark_Setup.exe`.

**Requirements**

| | |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Disk space | about 5 GB free (roughly 1.1 GB for the app plus 3.3 GB of AI models) |
| Internet | needed **once**, during installation, to download the AI models |
| Python | **not needed** — everything is bundled in the installer |

---

## 🛠️ Installation, step by step

1. **Download** `PDFmark_Setup.exe` from the [Releases page](../../releases/latest).
2. **Run it.** Windows will probably show a blue warning, *"Windows protected your PC"*. This is expected — see [the next section](#%EF%B8%8F-windows-protected-your-pc-smartscreen-warning) to get past it in two clicks.
3. Follow the installer. Choose a folder (the default is fine) and tick *"Create a desktop shortcut"* if you want one.
4. **Wait while the AI models download.** A small window titled *"Downloading AI models"* appears and the installer seems to pause. This can take several minutes, depending on your connection. **Do not close it.** It happens only once.
5. Click **Finish** to launch PDFmark.

The first start can take around ten seconds while the app loads; a loading screen is shown meanwhile.

---

## 🛡️ "Windows protected your PC" (SmartScreen) warning

When you run the installer you will likely see this:

> **Windows protected your PC**
> Microsoft Defender SmartScreen prevented an unrecognised app from starting.
> Publisher: **Unknown publisher**

**How to continue**

1. Click **More info** (the small link in the warning text).
2. Click **Run anyway**.

*(If you do not see "More info", click the warning text itself and the link appears.)*

### Why does this appear?

This message does **not** mean the file was found to be malicious. SmartScreen shows it for any program that is both:

- **Not digitally signed.** Signing requires buying a code-signing certificate from a certificate authority, which costs money every year. PDFmark is a free project and is not signed yet, so Windows lists the publisher as "Unknown".
- **New and rarely downloaded.** SmartScreen builds a "reputation" for each file based on how many people have run it. A new or rarely downloaded installer has none yet, so Windows warns by default.

Many legitimate free tools show the same warning for these reasons.

### How to be sure you have the genuine file

- Download **only** from this repository's [Releases page](../../releases/latest).
- Optionally verify the file. In PowerShell, run:

  ```powershell
  Get-FileHash .\PDFmark_Setup.exe -Algorithm SHA256
  ```

  and compare the result with the checksum published in the release notes.

If you are not comfortable running an unsigned installer, you are free to skip it — we would rather you decide with the facts than click through blindly.

---

## 🧰 Troubleshooting

| Problem | What to do |
|---|---|
| Installer seems frozen at the end | It is downloading the AI models. Wait; it can take several minutes. |
| Quality / Smart modes fail, Fast works | The models did not finish downloading. Check your internet connection and reinstall. |
| Window stays blank or the app will not open | Install the [Microsoft WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already present on most Windows 10/11 PCs) and try again. |
| App shows "Not responding" | Wait a few seconds; the app restarts itself automatically if it hangs. |
| Something else goes wrong | The app writes a log to `%APPDATA%\PDFmark\pdfmark.log`. Open an [issue](../../issues) and attach it. |

**Uninstall:** *Settings → Apps → Installed apps → PDFmark → Uninstall.* Your converted Markdown files are not touched.

---

## ✨ Features

* **Three conversion engines**, switchable right from the UI:
  * ⚡ **Fast** — no AI, converts in seconds. Best for plain text papers and reports.
  * 🧠 **Smart** — hybrid: every page converts fast, but pages that look like they hold a table, heavy math, or a scan are reprocessed with the Quality engine. Close to Quality's accuracy at a fraction of the time.
  * 🎯 **Quality** — full AI layout analysis and OCR. Most accurate for scanned or complex documents, but slower.
* Cancel a conversion at any time.
* Settings (preferred engine, output folder) persist between launches.
* Detailed processing log, plus a log file on disk for troubleshooting.

---

**Developed by:** Mohamed Ezaldine
