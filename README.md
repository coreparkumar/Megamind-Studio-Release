# Megamind-Studio-Release
Your Offline Content Marketing Studio
# Megamind Content Studio (v1.0 Release)

<p align="center">
  <strong>Local-first AI studio for turning rough ideas into polished posts and story-driven content.</strong>
</p>

<p align="center">
  Desktop UX when you want to steer. Folder-based service mode when you want the machine to keep moving.
</p>

<p align="center">
  <a href="https://github.com/coreparkumar/Megamind-Studio-Release/releases/download/Local-Marketing-Content-Studio/Megamind-Studio-V1.exe">
    <img src="https://img.shields.io/badge/Download-Megamind--Studio--V1.exe-brightgreen?style=for-the-badge&logo=windows" alt="Download Executable" />
  </a>
</p>

---

## 🚀 Quick Download & Install (Windows Executable)

For users who want to run the application directly without installing Node.js or Python environments:

1. **Prerequisite:** Ensure [Ollama](https://ollama.com/) is installed and running locally on your machine (`http://localhost:11434`).
2. Pull your preferred model (e.g., `ollama run storyteller` or `ollama run llama3`).
3. Download **`Megamind-Studio-V1.exe`** from the [Latest Release Page](../../releases/tag/v1.0.0).
4. Run `Megamind-Studio-V1.exe` to launch the standalone desktop app!

---

## 💡 What Makes Megamind Different?

Most AI writing tools stop at "generate text." Megamind Content Studio treats your local AI stack like a small, private production studio:

- **Local-First & Private:** Uses Ollama natively instead of outsourcing your writing pipeline to external APIs.
- **Dual Operating Modes:** Use the interactive Electron desktop UI or let the folder watcher run headlessly in background service mode.
- **Two-Stage Prompt Pipeline:** Separates initial raw research/ideation from platform-specific post formatting.
- **Story-Driven Focus:** Pre-configured with story-friendly models (`storyteller`) and comic-style narrative workflow defaults.
- **Windows-Native Production:** Includes zero-config batch scripts, watched input/output directories, and service runners.

---

## 🛠️ Operating Modes

### 1. Desktop GUI Flow
1. Enter your topic, context, target platform, mood, and model in the UI.
2. Generate an initial research draft via local LLM processing.
3. Review, edit, and refine your core message in the editor.
4. Format output specifically for channels like LinkedIn, Facebook, X, or Hashnode.
5. Export final posts to markdown or dispatch to configured platforms.

### 2. Folder Service Mode (Headless Automation)
1. Drop a `.txt` job file into the configured watched input folder (`SERVICE_INPUT`).
2. The headless Python background worker automatically claims the file and processes the job through Ollama.
3. Formatted outputs, JSON manifests, and logs are saved to `SERVICE_OUTPUT`.

---

## 🏗️ Architecture At A Glance

```mermaid
flowchart LR
    A["Electron Desktop Shell"] --> B["IPC Preload Bridge"]
    B --> C["FastAPI Backend Binary"]
    C --> D["Prompt Builder Service"]
    D --> E["Local Ollama Engine"]
    C --> F["Storage & File Exports"]
    G["Folder Service Runner"] --> C
    G --> F
