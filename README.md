<p align="center">
  <img src="docs/logo.svg" alt="Siraj: Keepers of the Light logo" width="220">
</p>

<h1 align="center">Siraj: Keepers of the Light</h1>
<h3 align="center">سِراج: حُرّاس النور</h3>

<p align="center">
  A third-person 3D puzzle-platformer about three friends who bring the light back to an old Cairo-inspired city.
</p>

<p align="center">
  <a href="https://yousefa7medmaher.github.io/siraj-web/"><img alt="Play in browser" src="https://img.shields.io/badge/%E2%96%B6%20Play-in%20your%20browser-f0a03c?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Unity 6" src="https://img.shields.io/badge/Unity-6000.6-222c37?logo=unity&logoColor=white">
  <img alt="URP" src="https://img.shields.io/badge/Render-URP-3d7bff">
  <img alt="C#" src="https://img.shields.io/badge/C%23-9-239120?logo=csharp&logoColor=white">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Web%20%7C%20Windows-2fbf71">
  <img alt="Language" src="https://img.shields.io/badge/Dialogue-Egyptian%20Arabic-ff8a2a">
</p>

---

## About

In the old city of **Al-Manara**, the lanterns protect the alleys every night of the moon sighting, and their light begins with one man: **Uncle Siraj**. On the eve of Ramadan, the **Shadow King** swallows the light, and Siraj vanishes. All that is left of his lantern are three glowing pieces, and each one gives a gift to one of three friends. To bring him back, they must light the great lanterns again, together.

This repository hosts the **playable web demo**: the first chapter, **The Old Market**, from the opening cinematic to the ending.

## Play

**▶ https://yousefa7medmaher.github.io/siraj-web/**

Runs in a desktop browser (Chrome, Edge or Firefox recommended). The first load can take a moment. If it runs slowly, lower the graphics quality in **Settings**.

## The heroes

| | Hero | Moves | Ability (E) |
|:-:|---|---|---|
| 🔵 | **Yousef**, the strong one | Pushes heavy crates | **Light Shield**: a dome of light that keeps shadows away |
| 🟢 | **Malak**, the agile one | Double jump, climbs walls | **Light Beam**: reveals hidden platforms and scares shadows |
| 🟠 | **Ahd**, the inventor | Steady and precise | **Spark**: powers distant receivers and lights far lanterns |

Switch heroes at any time. Every puzzle needs more than one of them.

## How to play

| Action | Keyboard / Mouse | Gamepad |
|---|---|---|
| Move | `W` `A` `S` `D` | Left stick |
| Camera | Mouse | Right stick |
| Run | `Shift` | L3 |
| Jump | `Space` | A / Cross |
| Interact / ability | `E` or left click | X / Square |
| Switch hero | `1` `2` `3` | LB / RB |
| Pause | `Esc` | Start |

**Goal:** light the small lanterns along the market, then ignite the **great lantern** at the end.
**Rules:** each hero has 3 hearts, and a shadow's touch costs one. Lit lanterns are checkpoints and safe zones. Lantern energy is shared by the party, and glowing embers refill it.
**Easy mode** is on by default and can be turned off in **Settings**.

## Features

- Three playable characters with instant switching and distinct abilities
- Data-driven puzzles: levers, pressure plates, crates, gates, lifts and hidden platforms
- Shadow enemies that patrol, chase and flee from light
- Dialogue system in **Egyptian Arabic** with right-to-left subtitles and optional English translation, plus a cinematic opening and ending
- Save system, settings menu (audio, graphics, controls) and pause menu
- URP lighting with bloom, tonemapping and colour grading
- Original synthesised music and sound effects (maqam Hijaz)

## Tech

- **Engine:** Unity 6 (6000.6) with the Universal Render Pipeline
- **Code:** C# with assembly definitions, the Input System (with a legacy fallback), and EditMode and PlayMode tests
- **Tools:** an Editor menu that generates every scene and prefab from code, plus a project validator
- **Hosting:** Unity Web build published to GitHub Pages by GitHub Actions

## Repository layout

```
build/                    Unity Web build (published as the site)
docs/logo.svg             Game logo
.github/workflows/        GitHub Pages deployment
```

<details>
<summary><b>Updating the web build</b></summary>

1. In Unity, make a Web build with **Compression Format = Disabled** (Player Settings → Publishing Settings).
2. Replace the contents of `build/` with the build output (`index.html`, `Build/`, `TemplateData/`).
3. Push to `main`. The **Actions** tab shows the deployment; the link does not change.

The Unity project also ships a one-command build: `Siraj.EditorTools.SirajBatch.BuildWeb` (run Unity with `-batchmode -buildTarget WebGL -executeMethod …`).
</details>

## Current status

This is a course project demo, and some things are still placeholders:

- Characters and buildings are built from simple shapes, not final models.
- Dialogue appears as Arabic subtitles; voice acting has not been recorded yet.
- The demo contains one chapter. Two more chapters (The Rooftops and The Catacombs) exist in the project but are not included here.

## Team

| Yousef Ahmed Maher | Ahd Elazab | Malak Hamdy |
|:-:|:-:|:-:|

## Credits

- **Cairo** font by Mohamed Gaber, [SIL Open Font License 1.1](https://openfontlicense.org)
- Music, sound effects, textures, logo and all game content: original work made for this project
