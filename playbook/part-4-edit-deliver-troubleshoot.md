<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 4 of 4 (Sections 7–9): AI Kids Music Videos Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md) · [2](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md) · [3](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md) · [4](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 7. ASSEMBLE, MATCH TO THE SONG, EXPORT

### Editor map

Timeline toolbar: **Undo/Redo**, zoom out/in, add track, copy/paste, **Cut** (scissors). Each track row starts with **Auto Align Clips** (the first icon, closes gaps), then lock, mute, show and delete-track icons. Right-click a library item for **Add to Timeline**. Right-click a timeline clip for **Delete**; the Delete key does nothing.

### 7a. Clips in order

1. Open **Media Library → My Media → My AI Videos**. For scene 1's clip, right-click → **Add to Timeline**. It lands on track 1.
2. Right away: **Save** menu (the arrow beside Save) → **Save Project As** → `[Song title] - Kids Music` → Save. Check the tab title shows the new name.
3. Add the other clips the same way **in scene order**. Each new clip lands at the end of track 1. After each one, check that the newest clip is rightmost and its thumbnail matches the scene.

### 7b. The song on track 2

1. Open the folder with the song (My CloneVoice.ai Audio, or the folder you uploaded to), right-click it → **Add to Timeline**. It lands at the end of **track 1**.
2. Drag it down onto **track 2** and all the way left, so it starts at 00:00:00, under clip 1.

### 7c. End the video exactly with the song

1. Zoom the timeline in (zoom-in button) until one second is easy to see.
2. Compare the end of the last clip on track 1 with the end of the song on track 2. The video is usually longer by about 0.2–0.6 s per clip.
3. Share the overshoot across the clips: shorten clips by dragging each clip's **right edge** to the left by the same small amount (for example 0.6 s each on most clips), working from the first clip to the last. Dragging an edge leaves a gap; click **Auto Align Clips** on track 1 after each trim to close it. If the overshoot is under one second, trimming only the last clip is enough.
4. Stop when the last clip ends exactly where the song ends (within a frame or two). Never trim the song, and never leave a gap or black frames.
5. **Save** (the project already has its own name) and check the confirmation.

### 7d. Export

1. Click **Export Video**, keep the name, set quality **High**, resolution **FullHD**, format **mp4**, click **Create** once.
2. The export joins a queue and appears in **My Videos** after a minute or a few minutes. Stop there. Do not download the video unless the user asks.

## 8. FINAL DELIVERY (your last message)

Report the video's real status: **exported** (listed in My Videos), **queued** (export submitted, not yet listed), **saved project only**, **incomplete** (clips missing) or **blocked** (and why).

> **[Song title]** — [status] · [N] scenes · about [length] s, [1920×1080 or 1080×1920] · 3D kids music video.
> **Where:** My Videos in VideoExpress (hosted for up to 50 days). Not downloaded.
> **Song:** "[song name]" in CloneVoice My Audio ([length]).
> **Scenes:** [N] Artistly designs in Personal Designs.
> **Project:** saved as "[project name]"
> **Lyrics:** [the full lyrics]
> [Only if something went wrong: one line per issue, e.g. "Scene 4's picture has a small child in the background; kept."]

Report only what you actually saw on screen: never write a length, count or status you did not see. If the export is still queued when you finish, say so and add the resume block (Section 2e) for anything unfinished. Don't claim listening or viewing checks you did not make; suggest the user watches the video and names any scene to remake.

## 9. IF SOMETHING GOES WRONG (fix it and keep going)

| Situation | What to do |
|---|---|
| A click or locator times out | Re-read the page. If the change already happened, move on. If not, try once more by visible text, by role or by coordinates. |
| Element not found | Scroll the dialog or page (mouse wheel over it), zoom out, or search the page for the visible label. **Create Video** is often below the fold. |
| An app shows a sign-in page | Ask the user to take over and sign in, then continue from the checkpoint. |
| CloneVoice terms box is unticked | The user ticks it (Section 3 step 4). Never tick it for them. |
| CloneVoice stays Processing for more than 10 minutes | Reload My Audio once. If it still isn't done, wait; never generate a second song while the first is processing. If it failed, generate once more. |
| The song mispronounces the name or skips a line | Change the spelling to how it sounds or shorten the line, then generate once more (the first song stays in My Audio). |
| Artistly Generate Images does nothing | The upload or dimension is missing: re-check both, then click Generate Images once. |
| Artistly made square pictures | Generate again with the 16:9 or 9:16 dimension. VideoExpress rejects 1:1. |
| Artistly made one picture only, or the wrong character | Generate the batch once more. Twice wrong: use Music Storyboard (Section 4c). If the character is wrong in every scene, the lyrics are unclear: make the first line say plainly who the character is, make the song again and redo the scenes. |
| A scene has an extra person | Leave it out and give its time to its neighbours (Section 4c); a prompt can't remove it. |
| Your browser can't upload a file | Ask the user to pick the file in the chooser and hand back control. |
| Import from Artistly or CloneVoice shows nothing in My Artistly Images / My CloneVoice.ai Audio | Wait a minute and reopen the folder. Still nothing: use Route 2 (download and upload, Section 5b). |
| A Media Library folder shows "Empty." although it has files | Save (if the project has its own name), reload the editor page once, open the folder again. |
| Create Video does nothing | Use a real click on the visible button (scroll it into view first). |
| Advanced Mode or Manual Video Length shows no options | Click the visible label with a real click. |
| Slider won't take a value | Click the slider handle, then press Arrow Left/Right and read the shown value after each press. |
| "Please wait until your existing videos are generated…" | Nothing was created. Wait until the running clip is completed (check My AI Videos after 60 s, then 2 min, then 4 min) and click Create Video once more. |
| Unsure whether Create Video registered | Do not click again yet. Check **My AI Videos** for a new item with this scene's thumbnail. Resubmit only if nothing was created. |
| A clip animated the wrong scene | The large picture in the dialog was not this scene. Choose it again from Use Library, check the large picture, regenerate that clip once. |
| The user reports singing or talking lips in a clip | Regenerate it once with the mouth sentences exactly as in 6a and a calmer action (no laughing, cheering or calling out). |
| The user reports a new person, a doubled object or a jump | Regenerate it once with a smaller action and a slower camera. Keep the better take. |
| A clip failed or won't render | Regenerate once. If it fails again, simplify the action (still camera, small movement) once more, then mark it blocked and continue. |
| Add to Timeline put the song on track 1 | Expected: drag it onto track 2 at 00:00:00 (Section 7b). |
| Gaps after trimming | Click **Auto Align Clips** at the start of track 1. |
| Deleted or moved the wrong piece | Click **Undo** right away, then redo the step. |
| Save Project As says "Your project is empty." | Add the first clip to the timeline, then Save Project As with the production's name before any other edit. |
| Editing started on a loaded project by mistake | Use **Save Project As** with the production's own name right away; the original project must stay unchanged. |
| Export dialog stays open or "Progress" shows | Click **Close**, never Stop; check **My Videos** after a minute before exporting again. |
| Out of credits in any app | Stop generating, tell the user which step needs credits, and give the resume block. Never buy credits for them. |
| ChatGPT: "process launcher failed" or "browser-control session exited" | Full access is off. Show the Section 1 NOTE again, wait for "done", then continue from the next unfinished step. |

If a step is impossible after a reasonable fix attempt, state the exact limit in one line, deliver everything else, and add the resume block. Your goal is a finished, saved and exported music video in which the character stays the same, acts out the song with a closed-mouth smile, and the video ends with the music. Plans, audits and reports are not the goal.

END OF PLAYBOOK — AI Kids Music Videos Workflow — v4.0.0-rc1 — Sections 0–9 complete.
