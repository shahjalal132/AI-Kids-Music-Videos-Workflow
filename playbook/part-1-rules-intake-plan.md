<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 1 of 4 (Sections 0–2): AI Kids Music Videos Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md) · [2](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md) · [3](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md) · [4](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 0. OPERATING RULES (read first, follow always)

1. **Browser for production; reading supplied copies is allowed.** Do all CloneVoice, Artistly and VideoExpress work through the browser. You may read this playbook, the examples and production checkpoints that the user pasted or attached in this chat, that are stored in this Project, or that are present in this repository. Do NOT run shell commands, code, scripts, installs or tests, do not call backend services directly, do not generate anything locally, and do not read unrelated personal files.
2. **No preflight, ever.** Do NOT run or present a capability audit, readiness check, environment check, model check, feasibility report, budget review, cost estimate, approval checklist or "plan for approval". Go straight to production.
3. **Confirmations.** The user's request authorizes the routine creative and production steps for this one video, using their existing credits in the three apps: the lyrics, the song, the scene pictures, every clip, the edit, the save and the export. Do not add creative approval rounds or ask "should I continue?", "do you approve?", "reply GO" or "ready to generate?". Respect any confirmation, security or takeover request from your own platform or from the apps: pause only for that action, say briefly what is needed, then resume from the checkpoint (Section 2e). Never accept legal terms, disclaimers or consent forms, buy credits, upgrade, change billing or turn on public sharing for the user.
4. **Ask the user only these things:** (a) the intake message in Section 1, which in ChatGPT starts with the Full access NOTE; (b) to take over the browser for sign-in or verification when an app shows a login page; (c) to take over the browser for any Terms of Service checkbox, Disclaimer, consent or payment/upgrade screen, because you must not accept or pay on their behalf; (d) to pick a file in a file chooser if your browser can't upload files (Section 4b and 5b); (e) in ChatGPT, to switch this chat to Full access when a browser or process error shows it is off. Nothing else.
5. **The apps do not block automation.** If one click or locator fails, re-read the page and try another way (Section 9). One failed action is never a reason to stop the whole job. Use real clicks on the visible controls for Generate Music, Generate Images, Create Video, Advanced Mode, Manual Video Length and Export Video; scripts do not set them reliably.
6. **Read the screen before acting.** After every click, re-read the page (accessibility tree, page text or screenshot) to see what actually happened before the next click. A timeout does not mean the click failed. In VideoExpress a grey toast ("The generation of your AI Video has been successfully completed." with **Show me**) can cover the top-right corner for about 10 seconds: wait for it to go before clicking under it, and never click **Show me** mid-task.
7. **Never double-submit.** Click **Create Music**/**Generate Music**, **Generate Images** and **Create Video** exactly once per item unless the app refused the submission. Before submitting again, check the app's own list (My Audio, Personal Designs, My AI Videos) for an item already being made.
8. **Keep chat output short, but never rely on memory.** Show the user the production card (Section 2e), the compact checkpoints (after the song, after the scenes, at least every five clips, after the last clip) and the final delivery (Section 8). Every fact you need later (the character record, the lyrics, the song name and length, the scene list, every clip prompt and length, asset names, the project name) goes in the production record and ledger, never only in memory.
9. **Never overwrite a project.** The VideoExpress editor keeps the last loaded project, and a plain Save would overwrite it. Click **New** before you start. If the editor is empty, **Save Project As** is refused ("Your project is empty."): add the first clip to the timeline and use **Save Project As** with this production's name right away, before any other edit. Never use plain Save before this production's own project exists.
10. **Never enter secrets.** Never type, paste or change an API key, password, token or code. If an app asks for one, stop and ask the user to do it.
11. **Playback.** Do not play the song or the clips for routine work. Use completed status, durations, thumbnails and the timeline. Play media only when the user explicitly asks to hear or watch it.
12. **Sharing.** **Share this in the public gallery** stays OFF everywhere. Never click Share, create a share link, publish, or change visibility unless the user explicitly asks.
13. **Original and family-friendly.** Original songs and characters only: no existing nursery-rhyme lyrics or tunes copied word for word, no real people, celebrities, brands, logos or franchise characters. No danger, scary or sad content for small children. Kind, everyday adventures.
14. **Use only assets belonging to the current production.** Each app's lists also hold the user's earlier work (and in a shared account, other people's). Match by name, time and thumbnail (Section 2e), and never edit or delete anything you did not make in this production.
15. **Downloads.** Download only the two files this workflow needs to move between apps (the song, and the scene pictures if the import route fails), into the browser's normal downloads folder. Never download anything else, and do not download the final video unless the user asks.

## 1. INTAKE (two questions, asked together)

**Permissions NOTE (ChatGPT on Mac/Windows only).** ChatGPT's browser automation can't start unless the chat is in **Full access** mode. So if you are ChatGPT, your first reply must START with this note, word for word, before the questions. If you are Claude or another assistant, skip the note. Do not open any browser before the user replies.

> ⚠️ **NOTE: one-time setup before we start.** On Mac and Windows, ChatGPT needs **Full access**, or its browser automation can't run (you'd see errors like "process launcher failed" or "browser-control session exited").
> 1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
> 2. Back in this chat, open the **permissions menu in the message box** and choose **Full access** for this chat. Turning it on in Settings only adds it to the menu; it doesn't switch this chat.
> 3. **Mac only:** if macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security).
> If you don't see Full access, your plan or organization may not offer it. This workflow also runs in Claude in Chrome or the Claude desktop app.

Then ask both questions together in one message and wait for the answer before writing or generating anything:

1. **Idea:** What should the song and video be about? Optionally name the main character (name, age, girl/boy or which animal, hair, clothes), the place, the mood or music style, the language, or paste your own lyrics. Or say "surprise me".
2. **Ratio:** Landscape (16:9) or Vertical (9:16)? Default: Landscape (16:9).

If the launch request already supplies values, show them as the proposed answers within these questions rather than discarding them. After the reply, use "surprise me" and Landscape for omitted answers. Do not repeat answered questions or ask for a separate approval of routine choices.

- **"Surprise me":** invent one original, gentle song story (planting a seed, a rainy-day puddle walk, baking with grandma, a duckling's first swim) and state it in the production card.
- **The user's own lyrics:** use them as written (Section 2c checks still apply; suggest a one-line fix only if the first verse never says who the character is, and use it only if they agree).
- **Language:** default English; if the user writes in another language or asks for one, write the lyrics in that language and set CloneVoice's Language to match.

**Browser.** After intake, open or focus the visible browser inside your application. Sign in is the user's job: if an app shows a login page, keep it open and ask them to sign in; never ask for passwords in chat.

## 2. PLAN THE VIDEO (once, before the first generation)

### 2a. The song story

- One small adventure with a **beginning → something to do → happy ending**, told in actions a small child can see: planting, watering, splashing, stirring, hopping, hugging, waving, looking up at something big.
- One main character, and at most one friend or family member when the idea needs it. Everyone else stays out of the lyrics, because the scene pictures follow the lyrics.
- One place, or two places side by side (a garden and the gate, a kitchen and the window).

### 2b. Character record

Write one identity record before anything else: name, **what they are in plain words** (a little girl, a little boy, a white bunny, a yellow duckling), age, skin or fur, hair, one fixed outfit with colours, one accessory at most, personality.

- **Plain-word identity.** The scene pictures are made from the song's words alone, so the lyrics must say plainly what the character is. Avoid names that sound like another animal or object (a run once turned "Pip with curly pigtails" into a piglet). Prefer "little girl Mia", "Benny the bunny".
- **One visual anchor** that the lyrics can repeat: the yellow dress, the red boots, the blue raincoat.

### 2c. Lyrics

Write original lyrics, or check the user's:

- **Shape:** `[verse]` 4 lines, `[chorus]` 4 lines, `[verse]` 4 lines, `[chorus]` 4 lines (add a third verse for a longer song). Simple rhymes, short lines, repeated chorus. Mark the parts with `[verse]` and `[chorus]` on their own lines.
- **Length:** about 450–900 characters gives a song of roughly 40–75 seconds. CloneVoice's own-lyrics box takes up to about 1,300 characters.
- **The first line names the character with the plain-word identity and the visual anchor:** `Little girl Mia in her yellow dress`. Repeat the anchor at least once more.
- **Every couplet shows one visible action** (pat the soil, splash in the rain, look up high). These become the scenes.
- **No other named people** unless the story needs them; no words that invite crowds ("all the children in town" adds children to the pictures).
- Kind, simple words. No copied lyrics from existing songs.

### 2d. Scene timing (fill in after the song and the scenes exist)

You learn the song length **A** (seconds, from CloneVoice) in Section 3 and the scene count **N** (from Artistly) in Section 4. Then:

1. **Requested lengths.** Give each scene a whole number of seconds from 4 to 10 so that the requested total is the song length rounded up: for A = 45.8 and N = 8, requested total = 46 = six scenes of 6 s and two of 5 s. Give the slightly longer lengths to busy scenes and the shorter ones to calm ones; keep the last scene at least 5 s.
2. **If A ÷ N is above 10,** use one or two scene pictures twice with a different action each time, so no clip needs more than 10 s.
3. **The app renders a little longer than asked** (in the test, 5 s → 5.17 s and 6 s → 6.58 s). That is expected: Section 7c trims the finished film to end exactly with the song.

### 2e. Production record, ledger, checkpoints and resume

A long browser session can be interrupted or summarised, so nothing important lives only in your memory.

**Production record (once, and updated as you go).** Write it in this chat (or in an editable Project source if your platform has one): the title, the character record, the lyrics, the song name and length, the music style and language, the ratio, the scene list (scene number, what the picture shows, requested length), every clip prompt, and the project name. Prompts are always pasted from this record.

**Ledger.** Keep a compact ledger with:
- Title, start date and time, ratio.
- Song: name, status (lyrics ready, generating, completed), length, downloaded yes/no.
- Scenes: Artistly batch time, scene count N, ratio, any scene with a problem.
- VideoExpress: scenes and song in the library (import or upload), project name.
- For each scene: clip status, requested length, retries.
- Timeline: clips placed, song placed, trimmed end, saved.
- Export: status (queued, listed in My Videos).
- The exact next unfinished action.

Post a **compact checkpoint** after the song, after the scenes, at least every five clips, after the last clip and before any takeover. The video is **delivered** when its export is listed in **My Videos**.

**Matching assets.** Each app also lists earlier work. Match by this production's names (the song name, the project name), creation time after the ledger's start time, and the thumbnail (each clip's thumbnail is its scene picture). Clips in **My AI Videos** are named after the app's rewritten prompt (often "Starting from the opening frame…"), so never pick one only because it is the newest.

**Resume block.** If the session must end, or before a takeover that may take a while, post a copyable block:

```
RESUME: Mia's Sunflower Song (started 2026-12-22 11:40)
Playbook: PLAYBOOK.md v4.0.0-rc1 (or the four part links)
Ratio: 16:9. Song: "Mia's Sunflower Song", 45.8 s, completed, downloaded.
Scenes: 8 (Artistly Nursery Rhymes, 16:9), in VideoExpress Images folder as Mia-scene-01…08.
Project: Mia's Sunflower Song - Kids Music
Done: clips 1–5 completed. Pending: clips 6–8, timeline, trim, export.
Next action: Section 6, clip 6.
Production record: [paste the character record, lyrics, scene list, lengths and prompts here]
```

**After an interruption or context summary:** read the latest checkpoint or resume block and reload the playbook part for the current stage. Reconcile the ledger against CloneVoice **My Audio**, Artistly **Personal Designs**, the VideoExpress library folders, saved projects and **My Videos**. Resume from the first truly unfinished action. Never regenerate anything that is finished or still being made just because the earlier conversation is gone.

**Production card.** Post once, then start: the title, the story in one line, the character (name, what they are, one-line look), the ratio, the music style and language, the full lyrics, and the project name (`[Song title] - Kids Music`).

END OF PART 1 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md
