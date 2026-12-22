# Prompts and timing

## Lyrics
- Shape: [verse] 4 lines, [chorus] 4 lines, [verse], [chorus] (a third verse for a longer song). Part labels on their own lines.
- About 450–900 characters → roughly 40–75 s of song.
- First line: plain-word identity + visual anchor ("Little girl Mia in her yellow dress"). Repeat the anchor. Avoid names that sound like another animal.
- One visible action per couplet. No extra named people, no crowd words.

## Scene timing
- A = song length, N = scenes kept. Whole seconds 4–10 per scene, summing to A rounded up (A = 45.8, N = 8 → 6,6,6,6,6,6,5,5). Last scene at least 5 s.
- A ÷ N above 10: reuse a picture with a different action.
- Renders run long (5 → 5.17 s, 6 → 6.58 s); the edit trims.

## Clip prompt form
```
Use the supplied image as the opening frame and keep [Name], [her/his/its] [visual anchor], the art style and the [place] exactly as they are. [Name] is [plain-word identity with hair/fur and outfit]. At the very beginning [Name] gently closes [her/his/its] lips into a small closed-lip smile and holds it unchanged for the rest of the clip: [her/his/its] lips stay sealed and [her/his/its] jaw, chin and cheeks stay still, with no speaking, singing, lip-sync or open mouth. [One main action from the picture's pose]. [Her/His/Its] [emotion] shows only through [eyes, blinks, eyebrows, head tilt, hands, posture]. [One or two moving things]. [One gentle camera move]. Only [Name] and no other people in the frame; nothing new appears.
```
- Keep the two closed-lip sentences and the last sentence word for word.
- One action, sized to the length. No laughing, cheering, calling, singing or humming. No durations in words.
- Two story characters in a picture: name both, close both mouths, "Only [A] and [B] in the frame".
- About 700–900 characters.

## Trim to the song
1. Song on track 2 at 00:00:00, clips in order on track 1.
2. Overshoot = end of last clip − end of song.
3. Under 1 s: drag the last clip's right edge. Otherwise shorten clips evenly by dragging right edges, with Auto Align Clips after each.
4. Never trim the song; no gaps or black frames.
