# Réplique

Learn French from the shows you watch. Réplique is a private Chrome extension that puts French and English subtitles on Netflix, lets you save the words and expressions you don't know with one click, and turns them into short lessons, per episode, in a side panel. A phone version lets you practise anywhere.

![French and English subtitles over a video, with the saved expression "tenir le coup" highlighted and its card open](docs/screenshots/overlay.jpg)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/learn.png" width="200" alt="Learn: the episode path"><br><b>Learn</b><br>Your path grows as you watch</td>
    <td align="center"><img src="docs/screenshots/phrases.png" width="200" alt="Phrases: a saved expression with examples"><br><b>Phrases</b><br>Meaning, scene, 3 real-life examples</td>
    <td align="center"><img src="docs/screenshots/lesson.png" width="200" alt="A lesson: say it out loud"><br><b>Lessons</b><br>Repeat → fill the gaps → from memory</td>
    <td align="center"><img src="docs/screenshots/progress.png" width="200" alt="Progress: streak, XP, level and weekly chart"><br><b>Progress</b><br>Streak, XP, levels, badges</td>
  </tr>
</table>

<sub>Screenshots use invented demo phrases from a made-up show. Background photo by Charlie Foster on Unsplash.</sub>

## What it does

**While you watch (Netflix in Chrome)**
- **Dual subtitles:** French on top, English underneath. The English line only shows what has been said so far. Netflix's own subtitles are hidden.
- **Hover a word** to see its translation (Chrome's free on-device translator, Chrome 138+).
- **Click a word to save it.** If it belongs to an expression ("tenir le coup"), the whole expression is saved. **Drag across words** to save a phrase. `Alt S` saves the whole line.
- **Saved words light up** in every later line where they come up, in their category's colour, including other forms of the word ("rayer" → "rayée").
- **No duplicates:** saving something already in your list just shows it, with "Already in your list ✓".
- **Make the subtitles yours:** hover them to resize French and English separately, drag them up or down, or slow the video down without changing the pitch.

**In the side panel**
- **A study card for every saved phrase**, written by AI: category (verb, noun, adjective, expression, slang), meaning, what it means in that scene, a tip, and 3 everyday example sentences. Uses **Gemini's free tier** by default, or Claude.
- **Learn, organised by show and episode:** each show is a level and each episode a unit. Inside an episode, the AI groups the phrases you saved by what they're about, not by grammar: topics such as 🔍 *The investigation*, 📰 *The press* or 👪 *The family*, each with a few short lessons ("Talk about the suspects"). New phrases wait in a "New phrases" row until there are 3, then join a themed lesson. All lessons are open, and a lesson counts as done once its phrases have been practised. Each lesson has four practice styles (Speaking drill, Tutor Q&A, Roleplay, Quiz), and each episode ends with "Check your progress". Show and episode details fill in automatically from Netflix, and you can change them with **Edit details**.
- **Your own topics:** not just shows. Type what you want to talk about ("Playing Catan", "At the doctor"), add any words or moments you want in it, and the AI writes the phrases people really use there, sorted into the same kind of lessons. **More phrases** adds to a topic later. Each topic also has **All the vocabulary**: the complete word list, grouped by meaning, to look up, hear or be quizzed on.
- **Spaced repetition:** every phrase has a memory score that goes up with right answers and down with mistakes, in every practice style. A phrase you know well comes back after 1, 3, 7, 14, 30 and then 60 days; one you get wrong comes back in 10 minutes. New lessons slip in a couple of due phrases from earlier ones.
- **Practice tab:** quick Verbs and Vocab lessons; **Smart Review** with your mastery score, 5 to 20 minute sessions, and a focus of Due now, Weakest or Newest; and **Mistakes**, collected from your Tutor Q&A and Roleplay answers, each showing what you said, the correction and why, with a short lesson.
- **Speaking lessons that play by themselves:** each phrase comes in a few sentences: a short base sentence, two close variations of it ("…ici depuis longtemps" → "…dans ce quartier depuis longtemps") and real-life examples. You hear a sentence with the words lighting up, say it, get a short tip, then say it again with words missing, and once with only the English to go on. Then all the phrases are mixed together, with more words hidden each round, and you finish from memory: you hear the English and answer in French. The mic opens by itself, the sentence fills in as you say it, and "Not quite" gives you a second try. Back, pause and skip controls sit at the bottom.
- **Tutor chat:** a short role-play written by your AI around a step's phrases ("Talk with your new neighbour…"). The tutor asks each question out loud, and a task tells you which phrase to use ("Réponds en utilisant « je suis arrivé(e) »", "Pose une question au tuteur…"). You tap the mic to answer (it listens until you press Send) or type. The AI checks that you used the phrase, plays a better version if needed and gives you another go, then replies in character and asks the next question. Every tutor message can be replayed, translated or hidden for listening practice.
- **Roleplay:** a free conversation with a character ("Rencontrer ton voisin"), with goals at the top built around a step's phrases. They tick off as you reach them. The character speaks first, in its own voice. Every answer is marked "Good response", "Fix grammar", "Improve word choice" or "Rephrase this"; tap the label to see the correction, with what changed crossed out and in green, plus a short explanation and Retry. "What should I say?" suggests a reply. At the end, "Where you can improve" lets you save corrections to your phrases, under *Corrections from your conversations*, so they come back in your lessons.
- **French levels:** every phrase gets a level from A1 to C2 (by AI), and the Progress tab has the main grammar rules of each level, sorted into needs work, learning, solid and not seen yet from your answers and mistakes. Each rule has an explanation, examples, your own mistakes and a short test, all built in.
- **Quiz (no talking):** for when you can't speak. Match pairs, pick the meaning, fill the gap, put words in order and type the missing words, built from your own phrases. Nearly right answers show in yellow with the right words marked, wrong ones get a short explanation, and they're kept under Mistakes to practise again. French is read out with sound effects, and one button mutes it all; missed questions come back once, and results count for spaced repetition.
- **Hear it:** a 🔊 button on every word, expression and example, using Gemini's natural French voices (cached after the first play). When Gemini's free limit runs out, an optional backup voice that runs on your own device takes over ([Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone, OpenRAIL-M; a 200 MB download from Settings), or else the best voice your browser has.
- **Phrases:** search in French or English (accents optional), filter by episode, category and practised or not yet, sort by when or how well you practised, jump back to the scene.
- **Progress:** streak, XP, levels, daily goal, weekly chart, badges. Light and dark themes.

**On your phone**
- The same Learn, Phrases, Progress and lessons at **https://vikatsukanova.github.io/replique/**. Add it to your home screen.
- Phrases and progress sync through a private, hidden folder in your own Google Drive.

## Install (once)

1. `npm install && npm run build`
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the `dist` folder.
3. Pin the Réplique icon and click it to open the side panel.
   - **On a second computer:** `npm run deploy-web` also copies the build to `My Drive/Replique` (Google Drive for desktop). Load that folder there instead. It has a fixed extension ID, and updates itself when the files change.
4. Get a free Gemini API key at https://aistudio.google.com/apikey (a Gemini app subscription doesn't include API access). In the side panel, open **Settings** (gear) → **AI & API keys** and paste it. Or choose Claude and paste an Anthropic key.
5. Optional: **Settings → More → Allow microphone** for the speaking exercises.

Turn off Language Reactor while using Réplique; both draw subtitles over the player.

## Shortcuts

| Where | What |
|---|---|
| Netflix player | Hover = translation · click = save · drag = save a phrase · Undo in the card |
| `Alt S` | Save the selection, or the whole line |
| `Alt R` | Replay the current line |
| `Alt B` | Blur / unblur the English line (hover to peek) |
| `Alt [` / `Alt ]` | Slower / faster playback |
| Hover the subtitles | Resize French and English, move them, change speed |

## Phone app & sync

Saving words happens on the computer: phone browsers can't run extensions, and the Netflix app can't be read. Everything else works on the phone.

**Already set up for this copy:** the phone app is hosted on GitHub Pages and the Google sign-in client exists, so you only need to:
1. On the computer: **Settings → Phone & sync → Connect Google Drive**, and sign in.
2. On the phone: open https://vikatsukanova.github.io/replique/, tap **Sign in with Google to sync**, then Share → **Add to Home Screen**.

On "Google hasn't verified this app", choose **Continue**: it's your own app in testing mode, and only you are allowed to sign in. Google may ask you to sign in again about once a week.

The computer syncs every 5 minutes while Chrome is open and a few seconds after you save something. The phone syncs when you open it, after lessons, and when you tap ↻. Your Gemini key and chosen voice sync too, so the phone uses the same natural voice. You can turn that off under **Settings → Phone & sync**. Other settings stay per device.

<details>
<summary>Setting it up from scratch (another account or a new copy)</summary>

1. Host `dist-web/` on a static host. `npm run deploy-web` publishes it to GitHub Pages (`REPO=you/replique` to change the target).
2. In [Google Cloud](https://console.cloud.google.com/): create a project and enable the **Google Drive API**.
3. **Google Auth Platform:**
   - **Branding:** app name and your email.
   - **Audience:** External, and add your Gmail as a **test user**.
   - **Data access:** add the scope `.../auth/drive.appdata`. It's non-sensitive, so no verification is needed.
4. **Clients → Create client → Web application:**
   - *JavaScript origin:* `https://<you>.github.io`
   - *Redirect URIs:* `https://<you>.github.io/replique/` and the `https://<id>.chromiumapp.org/` address shown in **Settings → Phone & sync**.
5. Put the Client ID in **Settings → Phone & sync**, or change the default `googleClientId` in `src/shared/storage.js`.
</details>

## Privacy & security

- **Storage:** phrases, progress and keys stay in the extension's storage on your computer (and in the phone app's storage).
- **What gets sent:**
  - Only the phrase you save, its subtitle line and the show name go to the AI you picked, to make the card. On Gemini's free tier, Google may use those requests to improve its products.
  - Translation runs on your computer.
- **Sync:** it uses only Réplique's own hidden Drive folder; it can't see your other files. The Gemini key and voice are included unless you turn that off. Other settings and the Anthropic key are never uploaded.
- **Keys:** API keys are sent only in request headers, never in URLs, and aren't part of the published phone app's code.
- **Hardening:**
  - Both apps run under a strict Content Security Policy, so only their own scripts can run.
  - Everything from outside (AI answers, the sync file) is cleaned before it's shown.
  - The Netflix page can't reach the extension's storage.
- **Worth doing:**
  - Restrict your Gemini key to the *Generative Language API* in Google Cloud.
  - Turn on two-factor sign-in for GitHub.
  - Note that the phone app shares the `vikatsukanova.github.io` origin with your other GitHub Pages sites.

## Development

| Command | Does |
|---|---|
| `npm run build` | Builds the extension into `dist/` and the phone app into `dist-web/` |
| `npm run watch` | Rebuilds the extension on save |
| `npm test` | Unit and smoke tests (subtitles, overlay, side panel, lessons, sync, security) |
| `npm run deploy-web` | Builds and publishes the phone app to GitHub Pages |

After a build, press reload on Réplique in `chrome://extensions` and refresh the Netflix tab.

```
src/
  inject.js          runs in the Netflix page: finds the subtitle tracks and episode info, seeks the video
  content.js         the overlay: dual subtitles, hover card, click/drag to save, toolbar, shortcuts
  background.js      saves phrases, asks the AI for study cards, voice, Google Drive sync
  sidepanel/main.js  Learn, Phrases, Progress, lessons, Settings
  web/               the phone app: stand-ins for the Chrome APIs, Google sign-in by redirect
  shared/            subtitles parsing, text matching, AI, voice, storage, sync, sanitising
static/              extension manifest, side panel HTML/CSS
web/                 phone app HTML and manifest
test/                node:test + jsdom tests
docs/screenshots/    README images
```

## Known limits

- Netflix changes its player from time to time. If subtitles stop appearing, the subtitle hook in `src/inject.js` probably needs an update.
- Netflix video can't be recorded (DRM), so pronunciation uses text-to-speech, and "Rewatch" jumps the video to that moment.
- Speech recognition uses the browser's built-in service, which needs an internet connection.
- Highlighting other forms of a word matches longer words by their beginning, so now and then a related word lights up too.
