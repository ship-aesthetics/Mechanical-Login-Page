# mechanica-login

> A Rube Goldberg machine login page. Every form interaction triggers a real mechanical chain reaction — gears spin, seesaws tip, balls roll, springs compress. Blueprint/sketch aesthetic. Zero libraries.

## What Happens

| Action | Machine Reaction |
|--------|-----------------|
| Focus username | Gear system spins up (3 gears mesh together) |
| Type username | Gears accelerate, pendulum swings, smoke puffs every 5 chars |
| Focus password | Spring compresses, seesaw tilts, ball starts rolling on track |
| Type password | Seesaw angle increases with each character |
| Check checkbox | Hand pointer activates, cart starts moving |
| Hit Submit | Full chain reaction — everything fires at max speed, success overlay |
| Click wrong | Machine shakes and rejects you |

## Stack

- Pure HTML + CSS + Vanilla JS + SVG
- Web Audio API (mechanical click sounds)
- Zero dependencies, zero frameworks
- Google Fonts: Special Elite, Courier Prime

## Local Dev

```bash
open index.html
# or
npx serve .
```

## Deploy

```bash
# Vercel (recommended)
npm i -g vercel && vercel

# GitHub Pages
# Push to repo → Settings → Pages → main / root
```

## Customization

| What | Where in code |
|------|--------------|
| Machine colors | CSS `:root` variables |
| Gear speeds | `inpName` event listener, `gearBig.style.animationDuration` |
| Sound frequencies | `playTick(freq, duration)` calls |
| Chain reaction timing | `setTimeout` delays in `fireChain()` |
| Machine parts | SVG elements inside `#machine-svg` |

## File Structure

```
mechanica-login/
├── index.html   ← everything
└── README.md
```

## License

MIT — steal the machine, build something weirder.
