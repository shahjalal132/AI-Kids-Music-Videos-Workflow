# Troubleshooting

## Running it in each assistant

| Assistant | How |
|---|---|
| ChatGPT desktop app (Mac/Windows) | **Work** + built-in browser, with **Full access** on for the chat (see [CHATGPT_SETUP.md](../CHATGPT_SETUP.md)). Sign in to the three apps in that browser |
| ChatGPT web or mobile | **Work** + cloud browser. Take over the browser to sign in to each app |
| ChatGPT Project | `SYSTEM_PROMPT.md` as a Project source, the short loader from CHATGPT_SETUP.md as the instructions |
| Codex | Open this repo with browser control: `Follow SYSTEM_PROMPT.md and make my kids music video.` |
| Claude | Claude in Chrome, or the built-in browser of the Claude desktop app |

## Symptom → fix

| Symptom | Fix |
|---|---|
| "process launcher failed" / "browser-control session exited" (ChatGPT) | Full access is off for this chat. Turn it on and reply `done` |
| The agent asks you to tick a terms box in CloneVoice | Read it, tick it yourself if you agree, hand control back |
| The agent can't upload the song to Artistly or files to VideoExpress | Pick the file yourself in the chooser and hand control back |
| The song mispronounces the character's name | Ask the agent to spell the name as it sounds and make the song again |
| The scene pictures show the wrong kind of character | The first line of the lyrics must say plainly who the character is ("Little girl Mia…", "Benny the bunny…"). Ask for new lyrics, a new song and new scenes |
| The pictures are square | Artistly's dimension was left at 1:1. Ask the agent to make the scenes again at 16:9 or 9:16 |
| A scene has an extra child or adult | That person stays in the clip. Ask the agent to leave the scene out |
| The imported scenes or song don't show up in VideoExpress | Ask the agent to download them and use Upload file (system prompt Section 5b) |
| A Media Library folder shows "Empty." | Reload the editor page once (after saving) and open the folder again |
| "Please wait until your existing videos are generated…" | VideoExpress makes one clip at a time. Nothing is lost; the agent waits and tries again |
| A clip looks like singing or talking | Ask the agent to remake that scene with the closed-lip sentences and a calmer action |
| The video runs past the end of the song | Ask the agent to shorten the clips by dragging their right edges and use Auto Align Clips (system prompt Section 7c) |
| The chat stopped partway | Paste the last checkpoint and reply `Resume this production from the checkpoint.` |
