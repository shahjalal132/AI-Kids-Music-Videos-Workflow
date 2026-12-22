# Changelog

## v4.0.0-rc2 (2026-12-22): one standalone system prompt

### Changed
- **`SYSTEM_PROMPT.md` now holds every instruction** (Sections 0–9). The prompt no longer opens a playbook from GitHub, so it works the same when pasted into a chat, added to a Project or copied from the community page.
- **Removed** `PLAYBOOK.md`, the four `playbook/` part files, `PROMPT_COMPACT.md` and `tools/split_playbook.py`; every file now points to `SYSTEM_PROMPT.md`.
- The instruction text itself is unchanged from rc1, apart from wording that referred to the playbook files.
- **Added rule 16, keep going until the video is delivered,** and a Section 9 row for a closed browser session. A test run stopped after setup, before the first image, because its browser session ended and the agent took "browser only" as a reason to stop. The agent now reopens the browser, checks its ledger and continues; it ends its turn only with the final delivery, a user takeover, or a step that still fails after the Section 9 fixes.

## v4.0.0-rc1 (2026-12-22): rebuilt for VideoExpress 4.0

A rewrite of the AI Kids Music Videos (nursery-rhyme music video) workflow, previously v2.12.0, a single 88,000-character system prompt with a JSON workflow file, a prompt-book file and state files. It now uses the same package layout as the Historical Documentary, VOX Style and English Learning workflows: a prompt, an example and an Agent Skill (rc1 loaded a public playbook in four parts; rc2 puts everything in the system prompt).

### Removed (permissions and claims that the agent must not take for the user)
- **The "Reply GO" approval round** and its long "what GO covers" lists. The two intake answers are the go-ahead; routine creative and production steps need no further approval.
- **Ticking CloneVoice's terms checkboxes for the user.** The agent never ticks a terms box; if one is unticked, the user takes over and decides.
- **"100% free" and "unlimited" claims, and plan claims** (concurrent generations, all-access). Each generation uses the user's credits in the app that makes it.
- **The model recommendation and agent-runtime key troubleshooting.**
- **"Never ask the user / never stop" persistence rules.** The agent pauses for any platform or app confirmation, takeover or consent screen.
- **All code and internals in the public prompt:** in-page scripts, simulated mouse events and drags, internal routes and page data reads, file-injection into the upload box, page CSS classes and item ids, the nine-point mouth-check gate, schema versions and the JSON state and prompt-book files. The agent now works only with visible controls and keeps a ledger and checkpoints in the chat.

### Changed for VideoExpress 4.0
- **One short clip prompt form** replaces the long mouth-locked template and its checks: opening-frame keep, identity, the closed-lip smile set once at the very beginning and held, one action, emotion through eyes/head/hands/posture, moving surroundings, one gentle camera move, "only [Name]… nothing new appears". In the test, all 8 clips held the closed-mouth smile (pictures with open-mouth smiles closed them within the first second).
- **Clip settings:** Advanced Mode on, video prompt enhancer off, **Video Only (No Sound)** on, Manual Video Length per scene. Clips are made **one at a time**: VideoExpress refuses a new clip while one is rendering.
- **Timing:** whole-second lengths summing to the song length rounded up; the app renders a little longer (5 s → 5.17 s, 6 s → 6.58 s); the edit shortens clips by dragging their right edges and **Auto Align Clips**, so the video ends exactly with the song.
- **Song on track 2:** Add to Timeline puts audio at the end of track 1; the prompt drags it to track 2 at 00:00:00.
- **Getting the files in:** the built-in **Import from Artistly** and **Import from CloneVoice.ai** first; if they show nothing, download and **Upload file**.
- **CloneVoice's new music page:** Your Lyrics (up to about 1,300 characters) with the **Kids-Rhymes** style chip, Lyric Preview, Generate Music, My Audio, Download.
- **Artistly Nursery Rhymes:** pictures come back in song order in Personal Designs; the dimension must be changed from 1:1 to 16:9 or 9:16.
- **Scene check before animating:** a picture with an extra person is left out and its time given to its neighbours, because no prompt removes a person the picture already shows.
- **Lyrics carry the identity:** the first line names the character in plain words with one visual anchor (kept from the old lesson where "Pip with curly pigtails" became a piglet).

### Tested (2026-12-22)
"Mia's Sunflower Song", Landscape: song in pre-release CloneVoice (45.8 s, every lyric line sung correctly), 8 scenes from Artistly production Nursery Rhymes (same character in all 8), 8 clips in pre-release VideoExpress with 0 retries, trimmed and exported FullHD at 45.84 s with the song in sync. Findings: one scene picture had a small extra child in the background that stayed in its clip (now the scene check); on that VideoExpress server the Artistly and CloneVoice imports reported success but nothing appeared, so the files were uploaded (route 2); a library folder showed "Empty." until the editor was reloaded.

### Not yet verified
- VideoExpress production, and the built-in Artistly / CloneVoice imports there.
- Downloading scene pictures from Artistly Personal Designs (route 2 was tested with the pictures already on disk).
- Vertical 9:16 end to end, songs longer than about a minute, clips longer than 6 s, two-character songs, the Music Storyboard fallback.
