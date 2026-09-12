# 🚀 Antigravity Skills & Rules Collection (`antigravity-skills-md`)

A curated collection of production-grade **Skills** and **Rules** for **Google Antigravity AI**.

- **Skills** are on-demand cheatsheets and multi-step runbooks.
- **Rules** are always-on workspace constraints that automatically enforce coding standards, lint quality, and project hygiene in the background.

---

## 📦 What's Included

### 📱 Skills
- [`lean-flutter-dev`](./skills/lean-flutter-dev/SKILL.md): Universal production-grade development, best practices, and size-optimization runbook for **Flutter** mobile applications.

### 📋 Rules
- [`lean-flutter-codebase`](./rules/lean-flutter-codebase.md): Always-on workspace rule for Flutter projects enforcing production-grade clean code, zero linter issues, async context safety, and prevention of junk files.

---

## 🛠️ How to Install & Use

### 1. Installing Skills

**Global Installation** (Available across all projects on your machine):
- **Windows**: `C:\Users\<YourUsername>\.gemini\config\skills\lean-flutter-dev\SKILL.md`
- **macOS / Linux**: `~/.gemini/config/skills/lean-flutter-dev/SKILL.md`

**Project Installation** (Shared with your team via Git):
- Copy `skills/lean-flutter-dev/SKILL.md` to `.agents/skills/lean-flutter-dev/SKILL.md` in your project repository.

---

### 2. Installing Rules (Always-On Guidelines)

Rules automatically guide Antigravity AI while editing any file in your workspace:

**Project Rule Installation**:
- Copy `rules/lean-flutter-codebase.md` into your project as `.agents/rules/lean-codebase.md` or append it to your project root `AGENTS.md` / `GEMINI.md`.

```bash
mkdir -p .agents/rules/
cp rules/lean-flutter-codebase.md .agents/rules/lean-codebase.md
```

---

## 💬 How to Use Skills in Chat

Once installed, Antigravity automatically detects relevant skills, or you can invoke them explicitly:

```text
"Use lean-flutter-dev to implement the new feature."
```
```text
"Follow lean-flutter-dev to refactor the data layer and build release APKs."
```

---

## 📄 License

MIT License. Free to use, modify, and distribute across all your projects and open-source software.
