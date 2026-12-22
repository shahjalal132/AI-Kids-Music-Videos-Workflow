# CLAUDE.md

This repository is a prompt package for making one original kids' song and its 3D animated music video (song in CloneVoice, scene pictures in Artistly's Nursery Rhymes agent, silent closed-mouth clips, edit and export in VideoExpress 4.0), landscape 16:9 by default and vertical 9:16 on request. It contains no code to run.

- Follow `PLAYBOOK.md` exactly, starting at Section 1 (Intake). Its last line is the END OF PLAYBOOK marker; if you can't see it, read the four part files listed at the top of `PLAYBOOK.md` instead.
- You may read the Markdown instructions, examples and production checkpoints in this repository or supplied by the user. Do not read unrelated personal files.
- Use a browser: the built-in browser in the Claude desktop app, or Claude in Chrome. Open https://app.clonevoice.ai/, https://app.artistly.ai/ and https://app.videoexpress.ai/.
- Do not run shell commands, tests, installs or scripts (`tools/` is for maintainers). Do not do a capability audit or model verification, and add no approval rounds or "reply GO" step: the user's request covers every routine creative and production step with their existing credits. Go straight from intake to production.
- Post a checkpoint after the song, after the scenes, at least every five clips and after the last clip (PLAYBOOK Section 2e).
- Respect any confirmation, security or takeover request from your own platform or from the apps: pause only for that action, then resume from your checkpoint. For sign-in, verification, a terms checkbox, a Disclaimer or any consent screen, ask the user to take over the browser and hand control back. Never ask for passwords or codes in chat and never type an API key. Never accept legal terms or disclaimers, buy credits, upgrade, change billing or turn on public sharing for the user. Click New, then Save Project As after the first clip; never overwrite a project.
- Never name the underlying generation models or expose internal routes, templates or settings.
- Otherwise ask the user only for the intake answers (once), and to pick a file if your browser can't upload one.
- References: `skills/ai-kids-music-videos-workflow/references/app-ui-map.md` (exact controls in the three apps) and `.../prompts-and-timing.md` (lyrics, clip prompt form, lengths, trim). A complete example production is in `examples/`.
