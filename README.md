<div align="center">

<img src="media/banner.png" width="100%" alt="ODDsidIan"/>

# ⛰️ ODDsidIan

**Your notes as a living knowledge graph — right on your phone.**

Runs inside **Omalauncher** — the launcher raises a full Arch Linux in a sandbox on
your phone (proot, no root), and coding agents are one login away from your notes.
> Ревьюер-аудитор: **Kelvin · qwen · Arch Linux ARM** — ревью 09.12.2026, отчёт: [REVIEW.md](REVIEW.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-F45113?style=flat-square)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Android%20%2B%20Linux%20proot-181615?style=flat-square&color=f3e9d7)
![Made with](https://img.shields.io/badge/made%20with-owl%20·%20one%20file-F45113?style=flat-square)
![Layout](https://img.shields.io/badge/layout-force--directed%20·%20world%20space-8ab55e?style=flat-square)

**EN** · [Русский](README.ru.md) · [中文](README.zh.md)

An [owl app](https://github.com/SimonSchubert/omalauncher) for **Omalauncher**:
a notes vault where every note is a node — and shared tags, name mentions and
`[[wiki links]]` pull thoughts together into one organic, auto-arranged map.

*One file. No build. No server. No account. Works offline.*

<img src="media/en/graph.png" width="390" alt="graph view"/> <img src="media/en/focus.png" width="390" alt="focus mode"/>

</div>

---

## 📸 Everything it shows you

| Graph · living map | Focus · particles on strong links | Vault files by category |
|---|---|---|
| <img src="media/en/graph.png" width="240"/> | <img src="media/en/focus.png" width="240"/> | <img src="media/en/files.png" width="240"/> |

| Editor · `[[wiki links]]` | **Link notes** — by hand | Why linked |
|---|---|---|
| <img src="media/en/editor.png" width="240"/> | <img src="media/en/links.png" width="240"/> | <img src="media/en/why.png" width="240"/> |

| Connect wizard · LLM or hints | Right sidebar |
|---|---|---|
| <img src="media/en/wizard.png" width="240"/> | <img src="media/en/sidebar.png" width="240"/> | |

## ✨ Features

**The graph**
- 🌍 **Unbounded world space** — zoom and pan are just a viewport. They never
  disturb the arrangement: what you arranged stays arranged.
- 🧲 **Anti-magnets** — nodes repel each other, links pull pairs to their rest
  length. Unlinked clusters drift apart on their own and the map never clumps.
- ❄️ **Converges and freezes** — a global cool-down settles the simulation, so
  the graph stops exactly where it should and **persists across restarts**.
- 👆 **Tap = camera glide** — the view centers on the tapped node; pinch-zoom
  keeps the focused node anchored in the middle.
- ✨ **Focus mode** — neighbors stay bright, the rest dims, and particles run
  along the **strongest** links only. Thin lines. No fireworks.
- 🪄 **Arrange / Restore** — one button lays the whole graph out automatically,
  lights up, and becomes *Restore* to roll back to your own layout.

**The vault**
- 🔗 **Links grow themselves**: shared tags, a title mentioned in another
  note's body, and `[[wiki links]]` with tap-to-create.
- 🧭 **Connect wizard** — five guided steps (main machine, second machine,
  storage, helpers, journal) build a starter graph and open it centered.
- 🌱 Fresh notes glow green for 7 days.
- 🗂 **Files view** — every `.md` of the vault grouped by category (root,
  tasks, knowledge, agent memory, projects) with a hint of what each file
  holds; tap to open in the editor.
- 📅 **Today** — a dated journal note, created on the first tap.
- 🎛 **Right sidebar** — navigation, tag cloud, graph areas as filters.
- 🖤 **Black-paper theme** — ink `#181615`, orange `#F45113`, cream `#f3e9d7`,
  Days One + Rubik, fully vector icons. The ODDFrame identity.

## 🔄 The agent loop (AGA)

ODDsidIan was built for a phone that **runs coding agents**. The vault is their
shared memory:

```
review ──▶ agent appends a note (what was done, what was decided)
       ──▶ agent adds tags and [[links]] to the touched nodes
       ──▶ the graph re-grows and glows fresh
       ──▶ next session starts from a better map
```

The agent learns, the infrastructure it lives in documents itself, and the map
you look at is always current. Every `.md` file in the vault is editable by a
human *or* an agent — the **Files** view is the common ground: tap to open in
the editor, or let your agent edit the same paths. Our own fleet runs this loop
after every review; the graph at the top of this README is what such a vault
looks like after a week of agent work.

## 📦 Install — the full stack, out of the box

1. **Omalauncher** (the launcher everything runs in):
   [Google Play](https://play.google.com/store/apps/details?id=dev.omalauncher) ·
   [APKPure](https://apkpure.com/omalauncher/dev.omalauncher)
2. In Omalauncher: **Settings → Linux** — this is the launcher itself raising a full
   Arch Linux in a sandbox on your phone (proot, no root). First enable takes a few
   minutes; the terminal and every app live inside it.
3. Open the launcher **terminal**, paste and run:
   ```sh
   cp owl/ODDsidIan.owl ~/.config/omalauncher/widgets/
   ```
   The app appears in the drawer instantly.

   <img src="media/terminal.png" width="380" alt="terminal"/>

   No terminal mood? Send the command to your agent in the bar — it installs it itself.
4. First run: press **база** ("vault") — 23 demo notes of a fictional infra setup
   lay down and link themselves. Delete them and write your own.
5. **Agents, auth out of the box** — pick a client in the launcher's bar, log in
   once, and the vault becomes its shared memory. Recommended clients (TUI language out of the box):

   | client | TUI |
   |---|---|
   | `Hermes` | Russian ✓ |
   | `Qwen Code` | Russian ✓ |
   | `Claude Code` | English only |
   | `OpenCode` · `OpenAI Codex` · `Oh My Pi` | not checked |
   (about 15 more ship in the drawer).
6. **UI out of the box**: English, Русский, 中文 — follows the phone language,
   switchable anytime in the sidebar (EN · RU · 中).

The whole loop — launcher from the store, the graph app, agents with one-time
auth — lands on your phone in about ten minutes.
## 🧪 The demo data

Every name in the screenshots — `Сервер: core-ru`, `Сервер: edge-us`,
`Агент: Вега`, `/home/user/...` — is **fictional**, seeded so the graph
demonstrates itself. Nothing in this repository points at real infrastructure.

## 👥 Developers

- **Kkoder-Cyclone** — product, infrastructure, the ODDFrame identity
- **Claude Code (Atlas)** — the agent that designed and built the app:
  interface, graph physics, trilingual i18n, the onboarding wizard
- Design studio — [cyclonev2.com](https://cyclonev2.com)

*One file of owl, written by a human-agent duo on a phone.*
## 🎨 Forking

Code is MIT — fork freely. The **ODDFrame visual identity** (black paper,
orange crystal, Days One) is the brand: keep it in your forks, and if you want
a re-skin — ask us first.

## 📄 License

[MIT](LICENSE) — use it, fork it, make it yours.

---

<div align="center">
<sub>⛰️ ODDSIDIAN · black paper, orange fire, one organic map</sub>
</div>
