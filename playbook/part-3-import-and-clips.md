<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 3 of 4 (Sections 5–6): AI Kids Music Videos Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md) · [2](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md) · [3](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md) · [4](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 5. INTO VIDEOEXPRESS

### 5a. New project

Open https://app.videoexpress.ai/ and click **New** (top bar) so no earlier project is loaded. Pick **Landscape 16:9** or **Vertical 9:16** at the left of the preview to match the production. Decline any popup that offers to make a ratio your default.

### 5b. Bring in the scenes and the song

**Route 1, the built-in imports (try first).**
1. **Import Media → Import from Artistly.** The newest designs are at the top. Tick this production's N scenes (they match the Personal Designs thumbnails) and click **Import** once.
2. **Import Media → Import from CloneVoice.ai (Audio, Music, …).** Set the category to **Music**, tick this production's song, click **Import Selected** once.
3. Open **Media Library → My Media → My Artistly Images** and **My CloneVoice.ai Audio** and check that the N scenes and the song are there. A new import can take a minute: leave the folder and open it again.

**Route 2, download and upload (if Route 1 shows nothing after two minutes).**
1. In Artistly **Personal Designs**, download each of this production's N scenes once, in order.
2. In VideoExpress **Media Library → My Media**, open a folder (for example **Images**), click **Upload file → Add files**, choose the N scene pictures and the song mp3 from the downloads folder (or ask the user to choose them if your browser can't upload files), and click **Upload files** once.
3. Rename nothing else. Record where the files landed.

**If a Media Library folder shows "Empty."** although the files exist: Save if the project already has its own name, reload the editor page once, then open the folder again.

## 6. THE CLIPS (one per scene)

Each scene becomes one silent clip that starts from its picture. The character acts the line of the song with eyes, head, hands and body, **with the lips closed**, so nobody seems to sing out of sync with the music.

### 6a. The clip prompt (copy this form; fill the brackets)

```
Use the supplied image as the opening frame and keep [Name], [her/his/its] [visual anchor], the art style and the [place] exactly as they are. [Name] is [plain-word identity with hair/fur and outfit]. At the very beginning [Name] gently closes [her/his/its] lips into a small closed-lip smile and holds it unchanged for the rest of the clip: [her/his/its] lips stay sealed and [her/his/its] jaw, chin and cheeks stay still, with no speaking, singing, lip-sync or open mouth. [One main action that matches this scene's lyric line, starting from the pose in the picture]. [Her/His/Its] [emotion] shows only through [eyes, blinks, eyebrows, head tilt, hands, posture, a little bounce]. [One or two moving things in the place: leaves, water, rain, clouds, an insect]. [One gentle camera move: slow push-in, slow drift, slow tilt up, slow pull-back]. Only [Name] and no other people in the frame; nothing new appears.
```

Rules:
- **One action per clip**, sized to its length (4–6 s: one small action; 7–10 s: one action and a settle). Start from the picture's pose; never describe a result the picture doesn't show yet.
- **Keep the mouth sentences word for word.** Expression goes to the eyes, eyebrows, head, hands and posture; never ask for a laugh, a cheer, singing, humming or talking.
- **No durations in words** ("for five seconds"): the length is set in the dialog.
- If the scene picture shows a friend who belongs to the story, name both and keep both mouths closed: `Mia and Grandma both close their lips…`, and end with `Only Mia and Grandma in the frame`.
- About 700–900 characters. Write all N prompts into the production record before the first clip.

### 6b. Settings and submit (per scene)

1. **Create with AI → Create Video From Prompt.** Check the ratio button at the top of the dialog (Landscape 16:9 or Vertical 9:16).
2. **Use Library** → open the folder with the scenes → click this scene's picture → **Choose**. The dialog shows the picture large at the top. If a strip of earlier pictures appears beside it, make sure the large, centred one is this scene.
3. Leave **Image Prompt** empty. **Use Consistent Character** off.
4. Paste the scene's prompt into **Video and Audio Prompt**, replacing anything left from the previous scene.
5. **Lipsync HD Video** off, **Narration Video** off, **Share this in the public gallery** off.
6. **Advanced Mode** on (real click on the label). In its panel: **Automatically enhance my video prompt** OFF, **Video Only (No Sound)** ON, **Manual Video Length, sec** ON, slider to this scene's requested length. Read the slider value back.
7. Click **Create Video** once (scroll it into view first). A message says your video will be in My AI Videos.
8. **One clip at a time.** VideoExpress refuses a new clip while one is still rendering ("Please wait until your existing videos are generated before creating more videos"). Wait until the clip shows completed in **Media Library → My AI Videos** (about one to two minutes), then go to the next scene. The settings stay set between scenes; re-check them and the slider every time.

### 6c. Check each clip (thumbnail and details only)

In **My AI Videos**, the clip's thumbnail is its scene picture and its details show the length (for example 6.583 s for 6, 5.167 s for 5). Record both. Regenerate a clip once only if it failed, shows the wrong scene, or the user reports a singing mouth, a new person or a jump. Post a checkpoint at least every five clips and after the last one.

END OF PART 3 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md
