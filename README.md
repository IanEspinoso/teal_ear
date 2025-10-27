# Teal Ear — OGG → Transcript → Summary → App

Teal Ear is a privacy-first pipeline that takes a downloaded **.ogg** audio file (≤ 5 minutes), **transcribes** it locally using Whisper/Faster-Whisper, and **summarizes** it into core bullet points.  
It now includes an optional **Kivy interface** for one-click WhatsApp audio processing — fully offline and cross-platform.

---

## 🚀 Features
- ✅ Input: `.ogg` (≤ 5 min), automatic duration/format validation  
- ✅ Preprocess: FFmpeg → 16 kHz mono WAV + normalization (+ optional VAD)  
- ✅ ASR: Faster-Whisper (CPU / GPU) with timestamps  
- ✅ Summarization: offline TextRank → compact bullets  
- ✅ Output: JSON + Markdown (+ optional SRT)  
- ✅ CLI: `teal-ear transcribe input.ogg -o out/`  
- ✅ GUI: Kivy / KivyMD app for desktop & Android  
- ✅ Privacy: Local-only mode by default  

---

## 🧩 System Requirements
- **Python 3.11+**
- **FFmpeg**
- (Optional) GPU with CUDA 11.8 + for Whisper medium/large
- (Optional) Android SDK + Buildozer for packaging

---

## 🧰 Quickstart (CLI)

# 1. Install system deps
brew install ffmpeg        # macOS
sudo apt install ffmpeg    # Linux
winget install Gyan.FFmpeg # Windows

# 2. Create environment
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install faster-whisper ffmpeg-python pydub langdetect typer sumy jsonschema rich

# 3. Run
teal-ear transcribe samples/voice.ogg -o out/ --model small --device cpu
Artifacts:

out/transcript.json – metadata + segments

out/summary.md – concise bullet summary

out/subtitles.srt – optional

🪶 Kivy App (GUI)
Why Kivy?
Cross-platform, offline, Python-native UI — ideal for WhatsApp audio.

Flow

Home screen → choose or drop .ogg

Progress screen → preprocessing → transcribing → summarizing

Results → transcript + summary + export buttons

Settings → model size / device / privacy mode

Optional Android share intent (“Send to Teal Ear”)

Tech stack

kivy, kivymd, plyer (native dialogs)

Threaded process_audio() wrapper around CLI logic

ProgressBar + toast updates

Build with Buildozer (Android) or PyInstaller (desktop)

Run GUI (dev mode)

pip install kivy kivymd plyer
python app/main.py
🧱 Project Structure

teal-ear/
  src/teal_ear/
    cli.py
    io.py
    preprocess.py
    asr.py
    summary.py
    export.py
  app/
    main.py          # Kivy launcher
    main.kv          # UI layout
    assets/
  tests/
    test_cli.py
    test_schema.py
  requirements.txt
  pyproject.toml
  README.md
🧪 Testing
pytest -q
# Checks schema validity, duration limits, WER thresholds
🔄 Roadmap
Release	Focus	Key Additions
R0	CLI MVP	≤ 5 min OGG → JSON + MD
R1	Longer files	silence-based chunking + stitching
R2	Smart summaries	NER + KeyBERT + dates/actions
R3	Kivy App	full GUI / drag-drop / mobile share
R4	Packaging	Buildozer (Android) + PyInstaller (Desktop)
R5	Cloud optional	API mode / translation / storage
R6	Governance	retention policies + audit logs

🔒 Privacy & Security
Local-only by default (no uploads).

Explicit opt-in for future cloud features.

Optional audio retention flag (--keep-wav default false).

Basic PII redaction before LLM summarization (cloud mode).

📜 License
MIT License (placeholder).

🙏 Acknowledgments
OpenAI Whisper / Faster-Whisper

FFmpeg project

Kivy & KivyMD maintainers

---

# 🟩 **HTML Version**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Teal Ear — OGG → Transcript → Summary → App</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
body {font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,sans-serif;line-height:1.5;max-width:860px;margin:2rem auto;padding:0 1rem;}
code,pre{background:#f4f4f4;border-radius:4px;padding:2px 4px;}
pre{padding:8px 12px;overflow-x:auto;}
h1,h2,h3{color:#036666;}
table{border-collapse:collapse;width:100%;margin:1em 0;}
td,th{border:1px solid #ddd;padding:6px 10px;text-align:left;}
</style>
</head>
<body>

<h1>Teal Ear — OGG → Transcript → Summary → App</h1>
<p><strong>Teal Ear</strong> is a privacy-first pipeline that processes <strong>.ogg</strong> audio (≤ 5 min) locally with Whisper/Faster-Whisper and produces concise summaries.  
Now includes a <strong>Kivy app</strong> for one-click WhatsApp audio processing.</p>

<h2>🚀 Features</h2>
<ul>
<li>Input validation (.ogg ≤ 5 min)</li>
<li>Preprocess with FFmpeg (16 kHz mono WAV + normalization)</li>
<li>ASR via Faster-Whisper (CPU/GPU)</li>
<li>Offline TextRank summarization</li>
<li>JSON/Markdown/SRT outputs</li>
<li>CLI &amp; Kivy GUI interfaces</li>
<li>Local-only privacy mode</li>
</ul>

<h2>🧰 Quickstart (CLI)</h2>
<pre><code>brew install ffmpeg        # macOS
sudo apt install ffmpeg    # Linux
winget install Gyan.FFmpeg # Windows

python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install faster-whisper ffmpeg-python pydub langdetect typer sumy jsonschema rich

teal-ear transcribe samples/voice.ogg -o out/ --model small --device cpu
</code></pre>

<h2>🪶 Kivy App (GUI)</h2>
<p><strong>Why Kivy?</strong> Cross-platform offline Python UI — ideal for WhatsApp audio.</p>
<ol>
<li>Home screen → choose or drop .ogg</li>
<li>Progress screen → preprocess → transcribe → summarize</li>
<li>Results screen → transcript + summary + export buttons</li>
<li>Settings panel → model / device / privacy options</li>
</ol>

<p><strong>Tech stack:</strong> kivy, kivymd, plyer + threaded processing.</p>

<pre><code>pip install kivy kivymd plyer
python app/main.py
</code></pre>

<h2>🧱 Project Structure</h2>
<pre><code>teal-ear/
  src/teal_ear/
    cli.py
    io.py
    preprocess.py
    asr.py
    summary.py
    export.py
  app/
    main.py
    main.kv
    assets/
  tests/
    test_cli.py
    test_schema.py
</code></pre>

<h2>🔄 Roadmap</h2>
<table>
<tr><th>Release</th><th>Focus</th><th>Key Additions</th></tr>
<tr><td>R0</td><td>CLI MVP</td><td>≤ 5 min OGG → JSON + MD</td></tr>
<tr><td>R1</td><td>Longer files</td><td>silence-based chunking + stitching</td></tr>
<tr><td>R2</td><td>Smart summaries</td><td>NER / KeyBERT / dates &amp; actions</td></tr>
<tr><td>R3</td><td>Kivy App</td><td>GUI / drag-drop / mobile share</td></tr>
<tr><td>R4</td><td>Packaging</td><td>Buildozer (Android) / PyInstaller (Desktop)</td></tr>
<tr><td>R5</td><td>Cloud optional</td><td>API / translation / storage</td></tr>
<tr><td>R6</td><td>Governance</td><td>Retention policies &amp; audit logs</td></tr>
</table>

<h2>🔒 Privacy &amp; Security</h2>
<ul>
<li>Local-only by default (no uploads)</li>
<li>Explicit opt-in for future cloud features</li>
<li>Optional retention flag <code>--keep-wav</code></li>
<li>Basic PII redaction in cloud summaries</li>
</ul>

<h2>📜 License</h2>
<p>MIT License (placeholder)</p>

<h2>🙏 Acknowledgments</h2>
<ul>
<li>OpenAI Whisper / Faster-Whisper</li>
<li>FFmpeg Project</li>
<li>Kivy &amp; KivyMD maintainers</li>
</ul>

</body>
</html>