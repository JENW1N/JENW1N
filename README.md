<h1 align="center">Jensen Kohlmeyer</h1>

<p align="center">
  <b>Mathematics research · Formal verification in Lean 4 · Interactive 3D software</b>
</p>

<p align="center">
  <a href="https://jenwin.io"><b>Website</b></a> ·
  <a href="https://www.linkedin.com/in/jensen-kohlmeyer-543b43385/"><b>LinkedIn</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lean_4-0A0A0A?style=flat-square&logo=lean&logoColor=white" alt="Lean 4">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
</p>

---

I work on open problems in number theory and combinatorics with a small research team
(Will Howe, Grant Huffman and Liam Kruer). We pair AI-assisted workflows with
machine-checked proofs, so every result ships with a paper, certificates, and a way to verify it yourself.

I also build software for the browser: a circuit simulator, physics-driven games, and 3D tools.

## Highlights

- **Prime gap record.** Two 8,262-digit consecutive primes at distance **122,290**, accepted by Prime Gap Records (Nov 2026). → [prime-gap-122290](https://github.com/JENW1N/prime-gap-122290)
- **Two more certified prime gaps** of **123,662** and **125,318**, with a proof paper and complete ECPP certificates. → [prime-gaps-123662-125318](https://github.com/JENW1N/prime-gaps-123662-125318)
- **Zarankiewicz number z(13,15;3,4) = 114**, proved with SAT refutations and 6,019 exact integer certificates. → [zarankiewicz-13x15-certificates](https://github.com/JENW1N/zarankiewicz-13x15-certificates)
- **Erdős problems.** Proofs and Lean 4 formalizations for problems 12, 156, 906 and 1057, submitted for prize review.
- **OEIS A046969, Conjecture I**, proved via von Staudt–Clausen and Kummer's congruence. → [bernoulli-denominator-identity](https://github.com/JENW1N/bernoulli-denominator-identity)

## Research

| Result | Area | Materials |
| --- | --- | --- |
| [Consecutive primes at distance 122,290](https://github.com/JENW1N/prime-gap-122290) | Computational number theory | Paper · ECPP certificates · verifier |
| [Consecutive primes at distances 123,662 and 125,318](https://github.com/JENW1N/prime-gaps-123662-125318) | Computational number theory | Paper · certificates · replay logs |
| [z(13,15;3,4) = 114](https://github.com/JENW1N/zarankiewicz-13x15-certificates) | Extremal combinatorics | SAT refutations · dual certificates |
| [Erdős 12: all three parts](https://github.com/JENW1N/erdos12-proof) | Additive number theory | 16-page paper · full Lean proof |
| [Erdős 156: small maximal Sidon sets](https://github.com/JENW1N/erdos-156-proof) | Additive combinatorics | Paper · Lean proof · axiom audit |
| [Erdős 1057: counting Carmichael numbers](https://github.com/JENW1N/erdos1057-lean) | Analytic number theory | 320-module Lean proof · verification report |
| [Erdős 906: cofinite derivative zeros](https://github.com/JENW1N/cofinite-derivative-zeros-order-one) | Complex analysis | Manuscript · order-one strengthening |
| [Erdős 790: sum-free subsets](https://github.com/JENW1N/erdos790-lean) | Additive combinatorics | Lean 4 formalization of Korsky's theorem |
| [Bernoulli denominator identity](https://github.com/JENW1N/bernoulli-denominator-identity) | Number theory | Paper (OEIS A046969) |
| [Collected manuscripts](https://github.com/JENW1N/complete-math-solutions) | Various | 10+ papers with Lean sources |

Review status is stated in each repository; prize and journal reviews are pending unless noted.

## Projects

### [ohmlet](https://github.com/JENW1N/ohmlet): hardware without the hardware
A photorealistic 3D breadboard simulator that runs in the browser. It has a custom analog solver
(modified nodal analysis with Newton–Raphson), behavioral 74xx/CD4xxx/555 chip models, path-traced renders,
and an AI panel that turns a description into a circuit tested in the simulator before you see it.
<br><sub>TypeScript · React · Three.js · Vitest</sub>

### [Rocket Wake](https://github.com/JENW1N/rocket-wake) · [▶ play](https://rocketwake.io/)
Multiplayer jet-ski soccer in the browser. A server-authoritative 60 Hz simulation handles boat buoyancy,
ball physics, matchmaking, ranked play, parties and accounts, with a Three.js client and a Vitest suite
covering the physics and match flow.
<br><sub>JavaScript · Node.js · WebSockets · Three.js · SQLite · Docker</sub>

### [Everwild](https://github.com/JENW1N/everwild-voxel) · [▶ play](https://minecraftish.com/)
A browser voxel game with an authoritative multiplayer server, a persistent shared survival world,
and automatic Skywars and Spleef rounds with spectator cameras.
<br><sub>JavaScript · Node.js · PostgreSQL</sub>

### [PONG PING](https://github.com/JENW1N/celluloid) · [▶ play](https://jenw1n.github.io/celluloid/game/)
Cel-shaded table tennis with real ball physics: drag, Magnus lift and rubber modeled as grip and slip, so spin
is something you control. Every 3D object is code and every sound is synthesized from the physics.
Built for 404 Game Jam 001.
<br><sub>JavaScript · Three.js · Web Audio</sub>

### [GOT 2 PEE](https://github.com/JENW1N/got2pee)
A first-person browser horror game set in real rooms captured as Gaussian splats. It has full controller support,
accessibility options, and in-page automated tests for rules, UI, sound and long soak runs.
<br><sub>JavaScript · Three.js · Spark</sub>

---

<p align="center"><sub>Open to research collaboration. Full portfolio at <a href="https://jenwin.io">jenwin.io</a>.</sub></p>
