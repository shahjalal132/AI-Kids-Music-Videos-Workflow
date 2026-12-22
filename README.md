# AI Kids Music Videos Workflow: VideoExpress 4.0 (v4.0.0-rc1)

**Give an idea and get back an original kids' song with its own 3D animated music video: one lovable character acts out every line of the song, scene by scene, exported as a finished video.**

Your AI agent does the work in three apps, in your own browser: it writes the lyrics and makes the song in [CloneVoice](https://app.clonevoice.ai/), turns the song into a set of scene pictures with Artistly's **Nursery Rhymes** design agent in [Artistly](https://app.artistly.ai/), then animates each scene, lays the song under it, ends the video exactly with the music and exports it in [VideoExpress](https://app.videoexpress.ai/). The character keeps a closed-mouth smile and acts with eyes, head, hands and body, so nobody seems to sing out of sync. No GO round, no audits and no approval rounds for routine creative steps: one reply from you, one finished video back.

> **Status: release candidate (v4.0.0-rc1, 2026-12-22).** Rebuilt for VideoExpress 4.0 in the same layout as the Historical Documentary, VOX Style and English Learning workflows. Tested once end to end ("Mia's Sunflower Song", 46 s, 8 scenes) with the Artistly production app, a pre-release CloneVoice and a pre-release VideoExpress: every clip kept the closed-mouth smile and the same character, with no retries, and the video ended exactly with the song. The VideoExpress production server has not been checked yet. See [CHANGELOG.md](CHANGELOG.md).

**Community page:** AI Kids Music Videos Workflow (see [docs/community-entry.md](docs/community-entry.md))

## Quick start (3 minutes)

1. **Sign in** to https://app.clonevoice.ai/, https://app.artistly.ai/ and https://app.videoexpress.ai/ in the browser your AI will use.
2. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md) and [docs/troubleshooting.md](docs/troubleshooting.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. The prompt's first message walks you through this.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to the three apps there.
   - **ChatGPT Project:** add [PLAYBOOK.md](PLAYBOOK.md) as a Project source and the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) as the Project instructions.
   - **Codex with browser control:** open this repo and ask it to follow PLAYBOOK.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
3. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo. No GitHub login is needed. If the page comes back cut off, the AI loads the same playbook in four parts.
4. **Answer the two questions** (or fill in the lines at the end of the prompt):

   | Question | Default |
   |---|---|
   | Idea | What the song is about, optionally the character, place, mood, language or your own lyrics; or "surprise me" |
   | Ratio | Landscape 16:9; Vertical 9:16 is also supported |

   Example: `Idea: a little girl named Mia in a yellow dress plants a sunflower seed and helps it grow. Ratio: Landscape.`
5. **Wait.** The agent writes the lyrics, makes the song, makes the scenes, animates them one by one, assembles and trims the video to the song, saves the project under its own name and exports it. It posts short checkpoints along the way so a stopped session can be resumed, and ends with the real status and the lyrics. It does not download the video.

The agent comes back to you only when an app needs you to sign in, shows a terms checkbox, Disclaimer or consent screen, asks you to top up credits, or when its browser can't pick a file for an upload. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms or disclaimers, buys credits, upgrades, changes billing or turns on public sharing for you.

## How it works

| Stage | What the agent does |
|---|---|
| Plan | An original song story with one main character, written down once: who they are in plain words and one visual anchor (the yellow dress), then the lyrics with [verse] and [chorus] parts |
| Song | **CloneVoice → Music → Create**, your lyrics, a kids' style, **Generate Music**, then **Download** the finished song |
| Scenes | **Artistly → AI Design Agents → Nursery Rhymes**: upload the song, pick 16:9 or 9:16, **Generate Images**. The pictures come back in song order (8 for a 46-second song) |
| Into VideoExpress | **Import from Artistly** and **Import from CloneVoice.ai**, or download and **Upload file** if the import shows nothing |
| Clips | One silent clip per scene from its picture (**Create Video From Prompt → Use Library**), with a closed-mouth smile written into every prompt, Video Only on, length set per scene |
| Edit | Clips in order on track 1, the song on track 2, each clip shortened a little so the video ends exactly with the song |
| Save and export | **Save Project As** under a new name (never overwriting), **Export Video** (High, FullHD, mp4), then listed in **My Videos**. Not downloaded |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub. Also what goes on the community page |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub (or from a Project source). Its last line is the END OF PLAYBOOK marker |
| `playbook/` part files | The same playbook in four parts, for when the full page comes back cut off: [part 1](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md) (Sections 0–2), [part 2](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md) (3–4), [part 3](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md) (5–6), [part 4](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md) (7–9) |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the routes, the Full access setting, the Project loader and where each prompt goes |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | A backup next to PLAYBOOK.md in a Project, or a paste when GitHub is unreachable |
| [examples/mias-sunflower-song.md](examples/mias-sunflower-song.md) | The tested production with the lyrics, scene list, lengths and every clip prompt written out |
| [skills/ai-kids-music-videos-workflow/](skills/ai-kids-music-videos-workflow/) | Agent Skill version with the app click map and the prompt and timing guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: read the instructions, run nothing, do the work in the browser |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [CHANGELOG.md](CHANGELOG.md) | What changed from the previous workflow and what is not yet verified |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How to put this version into the GitHub repo |
| `tools/split_playbook.py` | Maintainers only: regenerates the four part files from PLAYBOOK.md. The agent never runs it |

## Good to know
- It uses credits in all three apps: one song in CloneVoice, one Nursery Rhymes batch in Artistly, and one clip per scene in VideoExpress (8 for a 46-second song), plus any retries.
- VideoExpress makes one clip at a time, so a 45-second video takes about 15–20 minutes of clip time.
- The clips are silent; the song carries all the sound. Each clip ends up a little shorter than it was made so the video ends exactly with the music.
- A scene picture with an extra child or adult in it keeps that person in its clip. The agent leaves such scenes out; tell it if you'd rather keep one.
- AI video can still drift a little (a hand, a flower that moves too much). Watch the result before you publish, and ask the agent to remake any single scene.
- Exports stay in **My Videos** for up to 50 days. Nothing is ever shared to the public gallery.
- **Live checks (2026-12-22):** the whole chain ran once with the Artistly production app and pre-release CloneVoice and VideoExpress servers. On that VideoExpress server the built-in Artistly and CloneVoice imports showed nothing, so the files were downloaded and uploaded instead (both routes are in the playbook). Not yet verified: VideoExpress production, the imports on production, Vertical 9:16 end to end, songs over a minute, two-character songs, and the Artistly picture download step. See [CHANGELOG.md](CHANGELOG.md).
