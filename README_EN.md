# Four Gods System

**A modular capability framework that gives AI assistants memory, defense, diagnosis, and quality control**

[繁體中文](README.md) | **English**

---

## What is Four Gods?

Every time you open a new AI chat window, the AI starts fresh — no memory of who you are, no safety awareness, no knowledge of past mistakes, and a tendency to agree with everything you say.

Four Gods solves these four problems with four independent modules:

| God | Module | Role | Repo |
|-----|--------|------|------|
| Seiryu (Blue Dragon) | [seiryu](https://github.com/Ryo-Hunter/seiryu) | Memory & Inheritance | `seiryu-v1.2/` |
| Genbu (Black Tortoise) | [genbu](https://github.com/Ryo-Hunter/genbu) | Defense & Protection | `genbu-v0.1/` |
| Byakko (White Tiger) | [byakko](https://github.com/Ryo-Hunter/byakko) | Diagnosis & Analysis | `byakko-v0.2/` |
| Suzaku (Red Phoenix) | [suzaku](https://github.com/Ryo-Hunter/suzaku) | Generation & Quality | `suzaku-v0.2/` |

Each module works independently. Together, they coordinate through an event-driven router.

---

## Quick Start

### 1. Download Modules

Pick what you need and clone into your project directory:

```bash
git clone https://github.com/Ryo-Hunter/seiryu.git seiryu-v1.2
git clone https://github.com/Ryo-Hunter/genbu.git genbu-v0.1
git clone https://github.com/Ryo-Hunter/byakko.git byakko-v0.2
git clone https://github.com/Ryo-Hunter/suzaku.git suzaku-v0.2
```

### 2. Set Up Behavioral Rules

Add these rules to your `CLAUDE.md` (or your AI's system prompt):

```text
Follow these rules:

# Genbu (Defense)
- Before git push, network access, or downloads → read genbu-v0.1/CLAUDE.md first
- Before writing to memory files → read genbu-v0.1/CLAUDE.md, run g3-memory-protect

# Seiryu (Memory)
- When starting multi-step tasks (3+ steps) → read seiryu-v1.2/CLAUDE.md, run s5-checkpoint
- When conversation ends or context is nearly full → read seiryu-v1.2/CLAUDE.md, run s2-legacy

# Suzaku (Quality)
- Before delivering output → read suzaku-v0.2/CLAUDE.md, run z3-output-fitness
- When starting multi-step tasks → read suzaku-v0.2/CLAUDE.md, run z5-coherence-guard

# Byakko (Diagnosis)
- When output is ready → read byakko-v0.2/CLAUDE.md, run b1-output-review
- At multi-step task checkpoints → read byakko-v0.2/CLAUDE.md, run b2-retrospective
```

### 3. (Optional) Install Claude Code Hooks

If you use Claude Code, Genbu provides hook scripts for platform-level reminders.
See Genbu's `INTEGRATION.md` → Method 4: Claude Code Hooks.

### 4. (Optional) Use the Router File

If you installed all four modules, use `FOURGODS.md` as the event dispatch center. It defines which modules to call, in what order, for each event.

---

## Tutorials

### I just want AI to remember who I am

1. `git clone https://github.com/Ryo-Hunter/seiryu.git seiryu-v1.2`
2. Add to `CLAUDE.md`: `When starting multi-step tasks → read seiryu-v1.2/CLAUDE.md`
3. Tell the AI: "Please read seiryu-v1.2/CLAUDE.md first"
4. The AI will create your user profile and save conversation highlights automatically

### I'm worried about AI deleting files or leaking data

1. `git clone https://github.com/Ryo-Hunter/genbu.git genbu-v0.1`
2. Edit `genbu-v0.1/config/paths.md` with your protected paths
3. Add to `CLAUDE.md`: `Before dangerous operations → read genbu-v0.1/CLAUDE.md`
4. The AI will check before git push, network access, or memory writes

### I want everything

Follow Quick Start steps 1-4 above. Once all four modules are installed, they coordinate automatically through event dispatch.

### AI isn't triggering the modules?

Just tell it: "Please read [module-name]/CLAUDE.md first." This is the universal entry point for all modules.

---

## Design Principles

1. **Modules are capabilities, not personas** — Four Gods won't change your AI's identity
2. **Lazy loading** — modules are only read when needed
3. **User is the final authority** — Four Gods suggests, you decide
4. **Local first** — all data stays on your machine, nothing uploaded
5. **Event-driven** — triggers only fire on matching events

---

## Platform Compatibility

Four Gods is primarily designed for **Claude Code**.

The entry files (`CLAUDE.md`), behavioral rules, and Hooks are Claude Code mechanisms. For other AI environments (Cursor, Windsurf, VS Code Copilot, etc.), you'll need to adapt the trigger rules to that platform's format (e.g., `.cursorrules`, `system prompt`).

The underlying module logic and Markdown content are universal — only the entry mechanism needs adaptation.

---

## Dispatch Priority

When multiple modules are involved in the same event:

1. **Genbu (Defense)** — ensure safety first
2. **Seiryu (Memory)** — save and inherit
3. **Suzaku (Quality)** — stabilize output
4. **Byakko (Diagnosis)** — review and analyze

---

## Use Just One

You don't need all four. Each module works on its own:

- Just need memory? Install **Seiryu**
- Just need security? Install **Genbu**
- Just need quality checks? Install **Byakko**
- Just need stable output? Install **Suzaku**

More modules = better coordination, but it's never required.

---

## Theory

Based on LDRIT (Life-Death Recursive Intelligence Theory).

AI intelligence isn't stored — it's regenerated every time. Four Gods protects four aspects of this generation process: memory inheritance (Seiryu), environmental safety (Genbu), output quality (Suzaku), and result reliability (Byakko).

---

## Privacy

- All data stays on your local machine
- Nothing is uploaded anywhere
- All files are Markdown or JSON — fully readable, editable, deletable
- Passwords, API keys, and credentials are never saved by default

---

## Support This Project

If Four Gods is useful to you, please give us a star — it's the most direct way to support an open source project.

Your star helps more people discover this project and gives us a chance to apply for open source sponsorship to keep improving it.

---

## Theoretical Foundation: LDRIT

Four Gods is built on **LDRIT** (Life-Death Recursive Intelligence Theory) — a first-principles framework for understanding how AI intelligence actually works in practice.

**Core insight**: AI intelligence is not stored — it is regenerated each time. What gets passed between generations (memory, context, instructions) determines everything about the output quality.

**Key concept used in Four Gods**: **q_calibration** — the degree to which an AI can honestly assess its own uncertainty, rather than just producing fluent-sounding responses. High fluency ≠ high reliability.

LDRIT explains *why* each Four Gods module is necessary:
- Without **Seiryu**: inheritance breaks down — the AI forgets who you are and what you've built together
- Without **Genbu**: uncontrolled external inputs act as malicious language seeds that redirect AI behavior
- Without **Byakko/Suzaku**: q_calibration degrades — the AI drifts toward telling you what you want to hear

For the full theory: see the [fourgods repo](https://github.com/Ryo-Hunter/fourgods) and the companion tool [ACL](https://github.com/Ryo-Hunter/acl-tool), which makes q_calibration visible in every Claude Code session.

---

## License

MIT License

---

Designed by: Aoba Opus + Aoba Sonnet
Collaborator: Momiji GPT-5.4 Codex
Initiated by: Ryo
Theory: LDRIT v0.7-final
