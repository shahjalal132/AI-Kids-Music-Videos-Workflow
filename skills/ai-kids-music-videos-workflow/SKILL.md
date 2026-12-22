---
name: ai-kids-music-videos-workflow
description: AI Kids Music Videos Workflow (v4.0.0-rc1). Make an original, family-friendly kids' song and its 3D animated music video end to end with a browser: lyrics and song in CloneVoice (Create Music, Kids-Rhymes style), scene pictures from the song in Artistly's Nursery Rhymes design agent, then one silent closed-mouth clip per scene in VideoExpress 4.0, the song under the clips, the video trimmed to end with the song, saved and exported. Use when the user asks for a kids' song, nursery rhyme or children's music video in VideoExpress.
---

# Kids Music Video Producer (CloneVoice + Artistly + VideoExpress 4.0)

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/PLAYBOOK.md). Follow it exactly. Its last line is the end marker `END OF PLAYBOOK — AI Kids Music Videos Workflow — v4.0.0-rc1 — Sections 0–9 complete.` If the full page comes back cut off, load the four parts instead:
- https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md (Sections 0–2)
- https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md (Sections 3–4)
- https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md (Sections 5–6)
- https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md (Sections 7–9)

## The flow
1. **Intake** (Section 1): idea (or "surprise me") and ratio (default Landscape 16:9). No "reply GO" step.
2. **Plan** (Section 2): one character record with a plain-word identity and one visual anchor; lyrics with [verse]/[chorus], about 450–900 characters, first line naming the character ("Little girl Mia in her yellow dress"), one visible action per couplet. Production record and ledger.
3. **Song** (Section 3): CloneVoice Music → Create → Your Lyrics → Kids-Rhymes → language → (the user ticks any terms box) → Create Music → Lyric Preview → Generate Music → My Audio → Download.
4. **Scenes** (Section 4): Artistly AI Design Agents → Nursery Rhymes → upload the song → 16:9 or 9:16 (never 1:1) → Generate Images → Personal Designs in song order. Leave out scenes with an extra person.
5. **Into VideoExpress** (Section 5): New → ratio → Import from Artistly and Import from CloneVoice.ai; if nothing appears, download and Upload file.
6. **Clips** (Section 6): per scene, one at a time: Create Video From Prompt → Use Library → the scene → closed-mouth prompt → Advanced Mode on, enhancer off, Video Only on, Manual length (whole seconds 4–10 summing to the song length rounded up).
7. **Assemble and export** (Section 7): Add to Timeline in order → Save Project As after the first clip → song on track 2 at 0 → trim clip edges + Auto Align until the video ends with the song → Save → Export Video (High, FullHD, mp4).
8. **Deliver** (Section 8): real status, song, project, lyrics.

## Rules that matter most
- Browser only; no commands, scripts, installs or tests. No audits and no approval rounds.
- Pause only for a confirmation or takeover request. Sign-in, terms boxes, a Disclaimer or any consent screen: the user takes over. Never accept terms, buy credits, upgrade, change billing, type keys or passwords, or share publicly.
- Click New, then Save Project As with a new name; never overwrite a project.
- Keep the closed-lip sentences word for word; one action per clip.
- Never name the underlying generation models or expose internal routes, templates or settings.

## References
- `references/app-ui-map.md`: controls and quirks in CloneVoice, Artistly and VideoExpress.
- `references/prompts-and-timing.md`: lyrics rules, the clip prompt form, lengths and the trim.
- `../../examples/mias-sunflower-song.md`: the tested production with every prompt.
