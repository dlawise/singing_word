# Seasons · Sing the Word

52 weeks of scripture (Reveal, Reframe, Respond), KJV text. Opens on the current week.
Until you add a song, the app sings the week with your phone's voice over a tune.

## Make the songs with Gemini
1. In the app, under any verse, tap **Gemini prompt** (copies the prompt), open Gemini, paste, and generate.
2. Save the song, return to the app and tap **Add song** under that verse. It is stored on your phone and plays with the words highlighted.
3. Tap **Sing** to hear a week's songs in order. Long verses are split into parts of about 30 seconds each.
All 52 weeks' prompts are also in `gemini-prompts.md` if you prefer working on a computer.

Tips: keep the same style and singer for every song, listen once with the verse in front of you to confirm no words changed, and keep the saved song files in iCloud Drive as a backup. Use the home-screen icon so iPhone keeps the songs.

## Put it online (GitHub Pages)
Upload everything in this folder to a repository root; Settings, Pages, Deploy from a branch, main, root. Open the address in Safari, then Share, Add to Home Screen.
Optional: to serve songs from the site instead of the phone, put the files in `audio/` and list them in `audio/manifest.json` as `{"14":{"1":"wk14-1.mp3"}}` (week, then song number in that week).

## Notes
The KJV is public domain, but under a Crown patent in the UK, so check before publishing widely. Check Gemini's current terms for what you may do with the songs.
