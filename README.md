<div align="center">

[![Install](https://img.shields.io/badge/Install-.skill-5B4EE4?style=flat-square&labelColor=14151A)](#-install)
[![Master prompt](https://img.shields.io/badge/Any_AI-master_prompt-F59E0B?style=flat-square&labelColor=14151A)](master-prompt.txt)
[![Examples](https://img.shields.io/badge/Examples-3-14B8A6?style=flat-square&labelColor=14151A)](examples/)
[![Tests](https://img.shields.io/badge/Test_prompts-10-F472B6?style=flat-square&labelColor=14151A)](evals/test-prompts.md)

<img src="assets/banner.svg" alt="Learn Lean — Learn anything. Skip the filler." width="100%"/>

![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-5B4EE4?style=for-the-badge&labelColor=14151A)
![Topic types](https://img.shields.io/badge/Topic_types-7-F59E0B?style=for-the-badge&labelColor=14151A)
![Lesson stages](https://img.shields.io/badge/Lesson_stages-6-22D3EE?style=for-the-badge&labelColor=14151A)
![License](https://img.shields.io/badge/License-MIT-A3E635?style=for-the-badge&labelColor=14151A)

</div>

## ⚡ What it is
**Learn Lean** is an AI agent skill that teaches any topic fast. Name a topic and you get a 4-point orientation, only the essentials (each with what it does, when to use it and a real example), a cheat card, a practice task, and a menu to go deeper when you want. No history lessons, no filler, no questionnaire.

<img src="assets/lesson-flow.svg" alt="Lesson flow: Orientation, Foundation, Variant bridge, Cheat card, Practice task, Checkpoint" width="100%"/>

## 🧭 What makes it different
- **It picks the lesson shape itself.** Seven topic types: tools, programming languages, human languages, concepts, skills, fields and processes. Each gets its own layout.
- **Variant check.** If the answer depends on your setup (Mac vs Windows vs Linux, a version, a country), it teaches yours first, then shows what carries over, what differs, and why.
- **One question, max.** And only when the answer changes the lesson.
- **Depth on demand.** Go deeper, frameworks and mental models, use cases, or skip ahead. Nothing extra lands unless you ask.
- **Honest.** No invented commands, laws or numbers. Fast-changing facts get checked or flagged.

## 📦 Install
- **Claude:** upload `learn-lean.skill` (or the zipped folder) as a skill. See Anthropic's official docs on [using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).
- **Claude Code:** put the `learn-lean/` folder in `~/.claude/skills/`.
- **Any other AI (ChatGPT, Gemini, …):** paste [`master-prompt.txt`](master-prompt.txt) as your first message.

Test it with the prompts in [`evals/test-prompts.md`](evals/test-prompts.md) before you rely on it.

## 🚀 Usage
```
Learn Lean
```
or just name what you want:
```
Teach me Git, I'm on Windows and want to push my first project
```

## 🗂️ What's inside
```
learn-lean/
├── SKILL.md                 rules, opening message, 5-step workflow
├── references/              topic types, variant bridge, checkpoint modes, lean rules, edge cases
├── examples/                terminal (macOS), inflation, registering a business in Nigeria
├── evals/test-prompts.md    10 test cases with expected behaviour
├── master-prompt.txt        portable version for any AI
└── assets/                  logo, banner, lesson flow
```

## ⚠️ Limitations
- Fact-checking needs web search; without it, outdated items are labelled.
- Legal, medical and financial lessons are general knowledge, not professional advice.
- The examples are illustrative, not recorded outputs.

## 📄 License
MIT — see [LICENSE](LICENSE).

<div align="center">
<br/>
<img src="assets/logo.svg" alt="Learn Lean logo" width="64"/>
<br/>
<sub><b>Learn<span>Lean</span></b> · Learn anything. Skip the filler.</sub>
</div>
