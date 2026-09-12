# 🚀 Antigravity Skills Markdown Collection (`antigravity-skills-md`)

A curated collection of production-grade skills and workflow runbooks for **Google Antigravity AI**.

These skills act as intelligent cheatsheets and runbooks that guide Antigravity AI pair programming agents to write production-ready code, enforce best practices, and optimize application performance across projects.

---

## 📦 Available Skills

### 📱 [`lean-flutter-dev`](./skills/lean-flutter-dev/SKILL.md)
Universal production-grade development, best practices, and size-optimization runbook for **Flutter** mobile applications.

- **Production Quality First**: Clean architecture, robust error handling, state management separation, and testability are top priorities.
- **Natural Feature Growth**: App size scales naturally with features without artificial limits.
- **Zero-Waste Build Optimization**: Configures native library DEFLATE compression (`useLegacyPackaging = true`), R8 full mode, icon tree-shaking, and ABI splitting (`--split-per-abi`).
- **Safety & Code Hygiene**: Guards async `BuildContext` (`if (!context.mounted) return;`), requires 0 `flutter analyze` linter issues, and prevents temporary/junk files.

---

## 🛠️ How to Install & Use Skills

You can install skills from this repository in **two simple ways**:

### Option 1: Global Installation (Available across all projects on your machine)

Copy the desired skill folder from `skills/` into your global Antigravity config directory:

- **Windows**: `C:\Users\<YourUsername>\.gemini\config\skills\`
- **macOS / Linux**: `~/.gemini/config/skills/`

#### Command Line Examples:

**Windows (PowerShell)**:
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\lean-flutter-dev"
Copy-Item -Recurse -Force "skills\lean-flutter-dev\*" "$env:USERPROFILE\.gemini\config\skills\lean-flutter-dev"
```

**macOS / Linux**:
```bash
mkdir -p ~/.gemini/config/skills/lean-flutter-dev
cp -r skills/lean-flutter-dev/* ~/.gemini/config/skills/lean-flutter-dev/
```

---

### Option 2: Project Workspace Installation (Shared with your team via Git)

Copy the skill folder into your project's `.agents/skills/` directory:

```bash
mkdir -p .agents/skills/lean-flutter-dev
cp -r skills/lean-flutter-dev/* .agents/skills/lean-flutter-dev/
```

When committed to your repository, anyone on your team opening the project with Antigravity AI will automatically have access to the skill!

---

## 💬 How to Use Skills in Chat

Once installed, Antigravity automatically detects the skill when relevant. You can also explicitly trigger it in any chat prompt:

```text
"Use lean-flutter-dev to implement the new dashboard feature."
```
```text
"Follow lean-flutter-dev to refactor the data layer and build release APKs."
```

---

## 📄 License

MIT License. Free to use, modify, and distribute across all your projects and open-source software.
