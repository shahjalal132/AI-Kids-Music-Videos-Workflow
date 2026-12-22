# Putting v4.0.0-rc2 on GitHub

Repo: https://github.com/shahjalal132/AI-Kids-Music-Videos-Workflow

This is **AI Kids Music Videos Workflow** v4.0.0-rc2: a release candidate for VideoExpress 4.0. It replaces the earlier nursery-rhyme music video workflow (v2.12.0).

`SYSTEM_PROMPT.md` is the whole workflow: everything below its line is pasted into a chat or onto the community page, and it loads nothing else. Edit that one file to change the workflow.

## (a) The repo: file tree

```
ai-kids-music-videos-workflow/
├── README.md               ← start here
├── SYSTEM_PROMPT.md        ← the whole workflow, one standalone prompt (ends with the END OF SYSTEM PROMPT line)
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, Project loader
├── AGENTS.md / CLAUDE.md   ← read the instructions, run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore
├── assets/thumbnail/       ← 1200×630 png to be added
├── docs/
│   ├── community-entry.md
│   └── troubleshooting.md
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

1. Create the repo (or rename the links if you choose another name: they appear in README.md, GITHUB_UPLOAD.md and `docs/community-entry.md`).
2. Commit with a message that names the version (for example `v4.0.0-rc2: ...`) and push to `main`.
3. Test the system prompt in a fresh chat.
4. Add the thumbnail under `assets/thumbnail/` and fill the community page from `docs/community-entry.md`.
