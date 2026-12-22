<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 2 of 4 (Sections 3–4): AI Kids Music Videos Workflow

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-1-rules-intake-plan.md) · [2](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-2-song-and-scenes.md) · [3](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md) · [4](https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 3. THE SONG IN CLONEVOICE

Open https://app.clonevoice.ai/ and go to **Music → Create** (the music creation page). If you see a choice between the old and new page, pick **New**.

1. **Lyrics mode:** choose **Your Lyrics** and paste the lyrics from the production record (with the `[verse]`/`[chorus]` lines). (**AI-Generated** writes lyrics from a 150-character theme; use it only if the user asks for it, and then check the first verse as in 2c.)
2. **Style:** click the **Kids-Rhymes** style chip (it fills a cheerful nursery-rhyme style) or type a short style that fits the idea (for a lullaby: soft, slow, gentle). Leave **Enhance with AI** off unless the style box is empty.
3. **Language:** pick the lyrics' language.
4. **Terms checkbox.** If the terms box is not already ticked, stop and ask the user to take over, read it and tick it themselves; never tick it for them. Then continue.
5. Click **Create Music** once. A **Lyric Preview** page opens. Check that the lyrics are exactly yours.
6. **Music Name:** the song title. If this page shows its own terms box unticked, the user ticks it (as in step 4).
7. Click **Generate Music** once. The app moves to **My Audio**.
8. Wait until the song shows **Completed** (usually one to three minutes; the status says Processing until then). Read its length (for example 00:46) into the ledger as A.
9. Click the song's **Download** button once. The mp3 goes to the browser's downloads folder. Record the file name.
10. Post the song checkpoint (title, length, downloaded).

If the song is listed twice (two takes), use the first completed one and say so in the checkpoint. Never generate another song because a page reconnected; check My Audio first.

## 4. THE SCENES IN ARTISTLY

### 4a. Open the Nursery Rhymes agent

Open https://app.artistly.ai/ → **Create Design** → **Fast AI Image Designer** → **AI Design Agents** → **Nursery Rhymes**. It has two inputs: **Upload Your Rhyme Audio** and **Select Image Dimension**.

### 4b. Make the scenes

1. **Upload Your Rhyme Audio:** choose the downloaded song file. If your browser can't upload a local file, ask the user to click the upload box, pick the song file from their downloads folder and hand control back.
2. **Select Image Dimension:** change the default **1:1** to the production ratio: **16:9 (1344 × 768)** for Landscape, or the 9:16 option for Vertical. VideoExpress only animates 16:9 and 9:16 pictures; 1:1 is rejected later.
3. Click **Generate Images** once. A "please don't close or refresh the page" progress screen stays up for a few minutes. Don't touch the tab.
4. When it finishes, the app opens **Personal Designs** with the new pictures at the top, **in song order** (scene 1 first). Count them: that is **N**. Write the scene list: scene number and what each picture shows.

### 4c. Check the scenes (look at the thumbnails)

- **Ratio:** every picture is 16:9 (or 9:16). If they are square, the dimension was not changed: make the batch again with the right dimension.
- **Main character in every scene** with the same look. One off scene: keep it if the story still reads, or leave it out and give its time to its neighbours.
- **Extra people.** A picture with an extra child or adult in it keeps that person in the clip: no prompt can remove what the picture already shows. A tiny figure far in the background is acceptable; a clear extra person is not: leave that scene out and give its time to its neighbours. If more than a third of the scenes have extra people, make the batch once more.
- **Open-mouth smiles are fine:** the clip prompt closes the mouth in the first second.
- **A batch of one picture** is a failed run: make the batch again once.
- If Nursery Rhymes fails twice, use **Music Storyboard** in the same AI Design Agents list: upload the same song, set the same dimension, and write its **Storyboard Style** box (150 characters max) as `3D cartoon, [plain-word identity, anchor], one character only, closed-mouth smile`.

Post the scenes checkpoint (N, ratio, any scene left out), then fill in the scene timing (2d).

END OF PART 2 OF 4. Next: https://raw.githubusercontent.com/shahjalal132/AI-Kids-Music-Videos-Workflow/main/playbook/part-3-import-and-clips.md
