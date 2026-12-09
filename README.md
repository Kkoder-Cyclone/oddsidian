<div align="center">

# ⛰️ ODDsidIan

**Your notes as a living knowledge graph — right on your phone.**

An owl app for [Omalauncher](https://github.com/SimonSchubert/omalauncher):
a notes vault where every note is a node, and shared tags, name mentions
and `[[wiki links]]` pull thoughts together into an organic, auto-arranged graph.

`MIT` · `owl` · `Android + Linux (proot)` · `works offline`

<img src="media/graph.png" width="380" alt="ODDsidIan graph view"/> <img src="media/focus.png" width="380" alt="ODDsidIan focus mode"/>

</div>

---

## Why

Notes apps give you a list. ODDsidIan gives you a **map**: infrastructure next to
projects, agents next to the engines they run on, journal entries glowing green
when they were touched this week. You see what your knowledge *is*, not just
where it is.

Built in OWL — the declarative UI language of Omalauncher — so the whole app is
**one ~1000-line text file**. No build step, no server, no account.

## Screenshots

| Graph | Focus + particles | Notes list |
|---|---|---|
| <img src="media/graph.png" width="250"/> | <img src="media/focus.png" width="250"/> | <img src="media/notes.png" width="250"/> |

| Editor with `[[wiki links]]` | Files of the vault | Right sidebar |
|---|---|---|
| <img src="media/editor.png" width="250"/> | <img src="media/files.png" width="250"/> | <img src="media/sidebar.png" width="250"/> |

## Features

**The graph**
- Force-directed layout in unbounded world space — Obsidian-style: zoom and pan
  are just a viewport, they never disturb the arrangement.
- Anti-magnets: nodes repel each other and never clump; links pull pairs to
  their rest length. Unlinked clusters drift apart on their own.
- Global cooling: the simulation converges and **freezes solid** — the graph
  stays exactly where you left it, even after a restart (layout is persisted).
- Tap a node → the camera glides to center it. Pinch-zoom keeps the focused
  node anchored in the middle.
- Focus mode: neighbors stay bright, dimming the rest; particles run along the
  strongest links only — thin lines, no fireworks.
- **Разложить / Restore**: one tap re-arranges the whole graph automatically;
  the button lights up and turns into *Restore* to roll back to your own layout.

**The vault**
- Links grow themselves: shared tags, a note title mentioned in another note's
  body, and `[[wiki links]]` with tap-to-create.
- Fresh notes pulse green for 7 days.
- Right sidebar: navigation, tag cloud, graph areas (filters).
- Files view: every `.md` of your vault with a hint of what it holds; tap to open
  in the editor.
- Today view: a dated journal note, created on first tap.
- Fully vector icons, "black paper" dark theme with an orange accent — the
  ODDFrame identity.

## Install

You need [Omalauncher](https://github.com/SimonSchubert/omalauncher) with the
Linux side enabled.

```sh
cp owl/ODDsidIan.owl ~/.config/omalauncher/widgets/
```

The app appears in the drawer instantly. Press **база** ("vault") on first run
to lay down the demo knowledge graph — 23 notes of a fictional infra/agents
setup that shows how linking works. Delete them and write your own.

## How edges are made

```
note "Сервер: core-ru"  tags: infra, server
note "RAG-хранилище"    tags: infra, knowledge
        └── body mentions "Сервер: core-ru"  → mention edge (strong)
shared tag "infra"                                    → tag edge
[[Знания MD]]                                         → wiki edge (strong)
```

Weak edges are drawn faint; a node's strongest links get the running particles.

## The demo data

All names in the screenshots — `Сервер: core-ru`, `Сервер: edge-us`,
`Агент: Вега`, `/home/user/...` — are **fictional**, seeded so the graph
demonstrates itself. Nothing in this repo points at real infrastructure.

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

### 🇷🇺 Коротко по-русски

**ODDsidIan** — заметки в виде живого графа знаний для Omalauncher.
Один файл owl: связи сами растут из общих тегов, упоминаний и `[[вики-ссылок]]`;
физика графа с «антимагнитами» и остыванием сходится и замирает — раскладка
сохраняется после перезапуска. Тап — камера доезжает до узла, щипок — зум
держит узел в центре. Кнопка «разложить» раскладывает граф автоматом и
превращается в «восстановить». Справа — сайдбар с навигацией, тегами и
областями; отдельная вьюха показывает все `.md`-файлы хранилища.

Установка: скопируйте `owl/ODDsidIan.owl` в `~/.config/omalauncher/widgets/`.
Данные на скриншотах вымышленные. Лицензия MIT.

</div>
