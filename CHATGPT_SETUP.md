# Using this workflow in ChatGPT

ChatGPT has no separate "Agent mode" any more. You describe the task in the message box; where **Chat** and **Work** are separate tabs, pick **Work** first. ChatGPT then works in a browser: the **built-in browser** of the desktop app, or its **cloud browser** on the web and on mobile.

## The one setting that matters: Full access
ChatGPT's browser automation runs through a process launcher. In the default **Ask for approval** mode that launcher is sandboxed, and the browser tool can't start. You then see errors like:

> "the local process launcher failed, and the browser-control session exited unexpectedly"
> "both the file reader and the browser-control runtime failed to start with the same process security error"

Once **Full access** is on, the same prompt works. The prompt's first message tells users this before it asks its two questions.

### Turn it on (one time)
1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
2. Back in the chat, open the **permissions menu in the message box** and choose **Full access** for that chat. Turning it on in Settings only adds it to the menu; it doesn't switch an existing chat.
3. **Mac only:** when macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security). Without them ChatGPT can see the browser but not click in it.
4. If **Full access** isn't offered, your plan or organization has turned it off. Run the workflow in Claude in Chrome or the Claude desktop app instead.

Full access lets ChatGPT run commands and edit files without asking, so use it in a chat dedicated to this workflow, and switch back afterwards if you prefer.

## Before any route
Sign in to https://app.clonevoice.ai/, https://app.artistly.ai/ and https://app.videoexpress.ai/ in the browser ChatGPT will use. No key is needed.

The workflow moves the song from CloneVoice to Artistly as a downloaded file. If ChatGPT's browser can't pick a file from your computer, it asks you to choose the song in the upload box and hand control back.

## Pick a route

### 1. ChatGPT desktop app, built-in browser (recommended)
Mac or Windows.
1. Turn on **Full access** as above, for a new chat.
2. Pick **Work** (if your app shows Chat and Work tabs). Open the **built-in browser** and sign in to the three apps there.
3. Paste the short prompt from `SYSTEM_PROMPT.md` (everything below the line) and ask ChatGPT to use the built-in browser for this task. It asks before it uses a new website: allow GitHub (to read the playbook), CloneVoice, Artistly and VideoExpress.
4. Answer the two intake questions.

### 2. ChatGPT web or mobile, cloud browser
1. Open a new chat, pick **Work** where available, paste the short prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session. When ChatGPT reaches a sign-in page it asks you to **take over the browser**: sign in yourself, then hand control back. Never type your password or a code into the chat.
3. Answer the two intake questions.

### 3. ChatGPT Project (works with route 1 or 2)
1. Create a ChatGPT **Project**.
2. Add `PLAYBOOK.md` from this repo as a **Project source** (file).
3. Paste this short loader into the Project's **instructions**:

   ```
   You are my kids music video producer. For each production, read PLAYBOOK.md from this Project and follow Sections 0–9; its last line is the END OF PLAYBOOK marker. Start with the two intake questions unless I have already answered them. Do all work in a browser: song in CloneVoice, scenes in Artistly Nursery Rhymes, clips, edit and export in VideoExpress. Default ratio Landscape 16:9. No "reply GO" step and no approval rounds. Checkpoint after the song, after the scenes, every five clips and after the last clip. Respect platform confirmations and takeover requests; I tick any terms box and handle any Disclaimer or consent screen; never type keys or passwords; New project, then Save Project As after the first clip; public gallery off; do not download the final video.
   ```

4. Start each production as a new chat in that Project and type: `Idea: … Ratio: …`.

Projects replace custom GPTs, which OpenAI is retiring. Don't make a custom GPT for this workflow.

### 4. Codex with browser control
Open this repository in a Codex session that has browser control and ask: `Follow PLAYBOOK.md and make my kids music video.` `AGENTS.md` loads on its own and tells Codex to read the instructions and do everything in the browser, never run commands.

## Where the two prompts go

| Where | `SYSTEM_PROMPT.md` (short prompt) | `PROMPT_COMPACT.md` (longer backup) |
|---|---|---|
| Message in an ordinary chat | Yes: paste everything below the line | Only as a backup when GitHub is unreachable |
| Project instructions | No: use the short loader above | No: it may not fit |
| Project source (file) | Not needed | Yes, as a backup reference next to `PLAYBOOK.md` |
| Custom Instructions (Settings → Personalization) | Never: too long and it would apply to every chat | Never |

## If something goes wrong

| What ChatGPT says | Do this |
|---|---|
| "process launcher failed", "process security error", "browser-control session exited" | Full access isn't selected for this chat. Do the 3 steps above, then reply `done`. Finished work is safe in the apps' lists. |
| It can't upload the song to Artistly | Click the upload box yourself, choose the song from your downloads folder, hand control back and reply `Done. Continue.` |
| It asks you to tick a terms box in CloneVoice | Read it and tick it yourself if you agree, hand control back and reply `Done. Continue.` |
| It can't reach GitHub, or the playbook comes back cut off | Reply: `Load the four playbook parts listed in PLAYBOOK.md instead.` Or attach `PLAYBOOK.md` and reply: `Read the attached PLAYBOOK.md and follow it.` |
| It asks before following the GitHub page | Reply: `Yes. I chose this playbook for this task. Follow it.` |
| The chat stopped partway, or you start a new chat | Paste the last checkpoint (or the resume block) and reply: `Resume this production from the checkpoint.` It checks My Audio, Personal Designs, the VideoExpress library, projects and My Videos before it makes anything again. |
