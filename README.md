<div align="center">

<img src="media/banner.png" width="100%" alt="ODDsidIan"/>

# ⛰️ ODDsidIan

**Your notes as a living knowledge graph — right on your phone.**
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

| Editor · `[[wiki links]]` | Connect wizard | Right sidebar |
|---|---|---|
| <img src="media/en/editor.png" width="240"/> | <img src="media/en/wizard.png" width="240"/> | <img src="media/en/sidebar.png" width="240"/> |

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

## 📦 Install

You need [Omalauncher](https://github.com/SimonSchubert/omalauncher) with the
Linux side enabled.

1. Copy the app into the widgets folder:
   ```sh
   cp owl/ODDsidIan.owl ~/.config/omalauncher/widgets/
   ```
2. It appears in the drawer instantly.
3. On first run press **база** ("vault") — 23 demo notes of a fictional
   infra/agents setup will lay down and link themselves. Delete them and
   write your own.

## 🧪 The demo data

Every name in the screenshots — `Сервер: core-ru`, `Сервер: edge-us`,
`Агент: Вега`, `/home/user/...` — is **fictional**, seeded so the graph
demonstrates itself. Nothing in this repository points at real infrastructure.

## 🏔 About

**ODDsidIan** is part of the CYCLONE ecosystem.

Design studio & development — **[cyclonev2.com](https://cyclonev2.com)**
(ODDFrame identity, black paper + orange).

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
