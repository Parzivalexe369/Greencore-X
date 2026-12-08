# GREENCORE X

/// nullspace interface · recovered unit GC-WS/IV

An atmospheric sci-fi terminal that runs entirely in the browser: a recovered research-lab computer, still running, still listening.

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```
npx serve .
```

Keep `fonts/` next to `index.html`, because the headings load `fonts/delight-vf.ttf` from there. React 18, htm and JetBrains Mono load from public CDNs, so the first load needs an internet connection.

## Commands

| Group | Commands |
| --- | --- |
| Nullspace | `signal` · `deep-scan` · `ghost` · `core` · `integrity` · `void` · `glitch` · `failure` · `matrix` |
| System | `help` · `about` · `whoami` · `date` · `neofetch` · `history` · `clear` · `reboot` |
| Diagnostics | `scan` · `processes` · `memory` · `network` |
| Visual | `hack` · `theme` |
| Extras | `session` · `hud` · `sound` · `echo` · `ls` · `cat` · `pwd` · `hint` |

Esc leaves any full-screen mode. Tab completes, ↑ ↓ browse history.

## Hidden story

Something on sublevel 4 never logged out. Leave the terminal open or run `deep-scan` to begin; `hint` nudges you when stuck, `forget --yes` resets progress.

## Built with

JavaScript (React 18 + htm), Canvas 2D, Web Audio, CSS. Single file, no build step, no backend.

## Credits

- Concept, character illustration and direction: Parzival
- Headings: Delight
- Text: JetBrains Mono

Everything shown is a simulation. No real hardware, networks or people are scanned.
