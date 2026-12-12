# pdp — emotes for the desktop pig

The pig on the Mac checks this repo every 3 hours for new emotes. It only downloads **pictures**
(PNG files) and the list in `emotes/manifest.json`. It never downloads or runs code.
The person using the pig can switch this off in the 🐷 menu ("Get new emotes from the internet").

## Add an emote

1. Make a PNG strip: square frames side by side, transparent background, pixel art.
   Leave about 3 empty pixels under the feet. Any frame size works (the pig is 52×52; 64×64 leaves room for hats).
2. Put it in `emotes/` with a lowercase name, for example `emotes/surprise.png`.
3. Add a line for it in `emotes/manifest.json`:

```json
{"id": "surprise", "title": "Surprise", "file": "surprise.png", "frames": 8, "fps": 8,
 "seconds": 6, "dates": ["03-14"], "bubble": "Surprise!"}
```

- `frames` — how many frames are in the strip
- `fps` — speed; `seconds` — how long it plays
- `dates` — `MM-DD` days it plays by itself (every ~15 minutes, and whenever the pig is clicked that day).
  Leave `[]` and it just joins the pig's random moves.
- `bubble` — optional speech bubble text (up to 60 characters)

## The birthday emote

`birthday.png` is ready. To make it play on the birthday, put the date in its `dates`, e.g. `"dates": ["07-21"]`.
