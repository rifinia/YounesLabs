# YounesLabs

Original animated videos made entirely in code with Claude Code: 3D scenes, characters, music and sound effects.

![Ilo vs Brakka](cover.jpg)

## Download

| File | What it is |
|---|---|
| [**anime-duel-skill.zip**](https://github.com/rifinia/YounesLabs/raw/main/anime-duel-skill.zip) | The Claude Code skill that makes original anime-style fights |
| [**ilo-vs-brakka.mp4**](https://github.com/rifinia/YounesLabs/raw/main/ilo-vs-brakka.mp4) | Example fight, 35 s, 720p. **Warning: flashing lights** |
| [**paper-plane.mp4**](https://github.com/rifinia/YounesLabs/raw/main/paper-plane.mp4) | A paper plane's journey through space and home, 37 s, 720p |

## Install the skill

1. Download and unzip `anime-duel-skill.zip`.
2. Move the `anime-duel` folder into `~/.claude/skills/`.
3. Start a new Claude Code session and type, for example:

```
/anime-duel a desert archer against an ice giant, 30 seconds
```

You need Node.js, FFmpeg and Python 3 with NumPy. Tested on an Apple M4 Mac only. The first project downloads three.js and Playwright's Chromium.

Please invent your own fighters rather than using characters from existing shows or games.
