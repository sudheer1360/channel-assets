# YouTube skill rules used by the daily video task

Source: https://github.com/Jakeschincariol/youtube-agent-skill (MIT, licence in LICENSE-youtube-agent-skill). Tools here run on plain Python 3, no network.

1. Read voice.md before writing any script.
2. HOOK: write FIVE candidate first lines (9 to 16 spoken words each), each from a different formula in hooks.json. Put them one per line in a temp file and run `python3 yt/hookscore.py --json <file>`. Keep the highest verdict, but never pick a hook that fails the pay-off test (the same video must deliver it). Record the winning hook, its verdict and formula in log.md. The score is a heuristic, not a promise; a low best score means rewrite once, then ship the best one.
3. Shape: hook, then within 15 seconds say what the video will do and start doing it (no intro, no greeting), then one idea per scene with on-screen text that matches the voice, then deliver the payoff out loud ("that's the fix"), then the outro.
4. YOUTUBE TITLE: write ten titles, run `python3 yt/title.py titles.txt` and use the best. Under 60 characters, topic keyword first, a number or name where true. For the Short's on-screen cover text use at most three words that do not repeat the title (`python3 yt/title.py --title "<title>" --thumb "<cover text>"`).
5. SEARCH TEST: write the three queries the video should win; the title and first two description lines must contain their words. Tags: 4 to 5, real spellings and tool names only.
6. Never invent a number, result or source.
