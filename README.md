# 🌟 Neon Simon

*Memory sequence game with glowing neon pads. Watch the pattern, repeat it. Classic Simon, upgraded glow.*

---

## What is this?

The classic electronic memory game Simon, but neon. Four glowing pads light up in a sequence. Watch carefully, then repeat the sequence by clicking the pads or pressing Q/W/A/S keys. Each round adds one more step to the pattern. The game gets progressively harder. Track your score and try to beat your high score (saved to localStorage). Simple, addictive, satisfying.

---

## Features

- **Classic Simon gameplay** — repeat increasingly long color sequences
- **Neon aesthetic** — glowing pads with vivid radial gradients
- **Visual feedback** — pads flash and scale when activated
- **Audio-free** — pure visual memory challenge
- **Control options:**
  - Keyboard: Q (green), W (red), A (yellow), S (blue)
  - Mouse/touch: click the colored pads
- **Score tracking** — points increase each round
- **High score persistence** — saved to localStorage
- **Progressive difficulty** — pattern grows by one each round
- **Status messages** — "Watch carefully...", "Your turn!", "Game Over!"
- **Single HTML file** — no dependencies

---

## How to Play

1. Open `index.html`
2. Press **START** or hit Space
3. Watch the pads light up in a sequence
4. After the sequence finishes, repeat it by clicking pads or pressing Q/W/A/S
5. Get it right? Next round adds one more step
6. Make a mistake? Game over — see your score, try again

**Goal:** Survive as many rounds as possible. Pattern length equals round number. Score increases each round.

---

## Rules

- Green pad → Q key
- Red pad → W key
- Yellow pad → A key
- Blue pad → S key

Sequence starts at 1 color, adds 1 each round. You must repeat the entire sequence in order. One mistake ends the game. High score is saved automatically.

---

## Technical Notes

- Sequence stored as array of color strings: `['green', 'red', ...]`
- Playback uses `setTimeout` with 400ms base delay
- Input locked during playback (`isShowingSequence` flag)
- Pad flash: add CSS class `active` for 300ms
- Score calculation: `score += level * 10`
- High score: `localStorage` under key `neonSimonHighScore`
- Touch events supported for mobile play
- responsive layout, works on mobile

---

## The Real Story

Simon is a timeless memory game from the 70s. I kept the core loop — watch, repeat, grow — but gave it a cyberpunk glow treatment. The neon pads feel like they belong on a spaceship console. No sound means you can play in silence (or hum your own tune). It's the perfect "just one more round" game.

Also: the center display shows current level. Subtle but helpful.

---

*Made with ✨ and some serious pattern memorization during a heartbeat build cycle.*

**Repo:** https://github.com/Kiloooai/neon-simon
