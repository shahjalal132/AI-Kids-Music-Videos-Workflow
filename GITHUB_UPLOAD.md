# Putting v4.0.0-rc1 on GitHub

Repo: https://github.com/shahjalal132/AI-Kids-Music-Videos-Workflow

The short prompt loads `PLAYBOOK.md` from the raw link without a login, so the repo must be **public** (or the playbook supplied another way):
`https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/PLAYBOOK.md`

This is **AI Kids Music Videos Workflow** v4.0.0-rc1: a release candidate for VideoExpress 4.0. It replaces the earlier nursery-rhyme music video workflow (v2.12.0).

The playbook is also published in four parts, for agents whose browser cuts the full page off (the `playbook/` folder on `main`):
- `https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md`
- `https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md`
- `https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md`
- `https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md`

After every change to `PLAYBOOK.md`, regenerate the four parts with `python tools/split_playbook.py .` and upload them in the same commit.

## (a) The repo: file tree

```
ai-kids-music-videos-workflow/
├── README.md               ← start here
├── SYSTEM_PROMPT.md        ← the short copy-paste prompt (loads PLAYBOOK.md from GitHub)
├── PLAYBOOK.md             ← the full instructions (ends with the END OF PLAYBOOK line)
├── PROMPT_COMPACT.md       ← backup version when GitHub is unreachable
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, Project loader
├── AGENTS.md / CLAUDE.md   ← read the instructions, run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore
├── assets/thumbnail/       ← 1200×630 png to be added
├── docs/
│   ├── community-entry.md
│   └── troubleshooting.md
├── tools/split_playbook.py
├── playbook/               ← PLAYBOOK.md in four parts
├── examples/
│   ├── README.md
│   └── mias-sunflower-song.md
└── skills/ai-kids-music-videos-workflow/
    ├── SKILL.md
    └── references/
        ├── app-ui-map.md
        └── prompts-and-timing.md
```

## (b) Upload steps

1. Create the public repo (or rename the links if you choose another name: they appear in PLAYBOOK.md, SYSTEM_PROMPT.md, CHATGPT_SETUP.md, README.md, GITHUB_UPLOAD.md, the skill, `tools/split_playbook.py` and `docs/community-entry.md`).
2. Commit with a message that names the version (for example `v4.0.0-rc1: ...`) and push to `main`.
3. Check that the five raw links open without login and each ends with its end marker.
4. Test the short prompt in a fresh chat.
5. Add the thumbnail under `assets/thumbnail/` and fill the community page from `docs/community-entry.md`.
