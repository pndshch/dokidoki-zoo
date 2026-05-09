# どきどき どうぶつえん / Doki-Doki Zoo

🫀 Tap along with real animal heartbeat rates — from a hummingbird's 1260-BPM buzz to a blue whale's 8-BPM boom.

**Ages 5–9.** Bilingual JP / EN. Single HTML file, no libs, mobile-first.

## Why

Tiny mammals' hearts beat **fast** and they live **short**. Huge mammals beat **slow** and live **long**. The product — total heartbeats in a lifetime — is roughly the same for every mammal: about a billion. (Heart rate–lifespan inverse law; Levine 1997.)

This is a **felt** lesson: hear and tap a hummingbird and a whale on the same screen. Your hands learn what no diagram can show.

## Mechanic

1. Pick one of 10 animals from the zoo grid.
2. The silhouette pulses + audio thumps at the animal's real BPM.
3. Tap along 16 times. Stars for in-rhythm taps.
4. Unlock a fact card: lifespan + estimated lifetime beats.
5. Collect all 10 → "**Big Discovery**" reveal screen + side-by-side **all 10 hearts beating in real time**.

## Animals

| Animal | BPM | Notes |
|---|---|---|
| 🐦 Hummingbird | 1260 | In flight — sounds like a buzz, not a beat |
| 🐭 House mouse | 600 | |
| 🐹 Hamster | 450 | |
| 🐱 Cat | 150 | |
| 🐶 Dog | 100 | |
| 🧒 Human (kid) | 80 | |
| 🦁 Lion | 50 | |
| 🐴 Horse | 40 | Sprinting hits 240 |
| 🐘 Elephant | 30 | 22 kg heart |
| 🐳 Blue whale | 8 | 4 BPM diving — heart the size of a small car |

## Tech

- Web Audio API: synthesized "lub-dub" with two frequency-decaying sine bursts per cardiac cycle. At BPM > 500, collapses to a single short thump. Above ~1000, individual beats merge into an audible buzz tone (which is itself the lesson for the hummingbird).
- `requestAnimationFrame`-driven beat scheduler keeps audio + visual locked together.
- localStorage persistence for unlocked animals.

## Credits

Pinda Lab · 2026
