# Arrhythmia Lab

**A live 3D heart you can push into a dangerous rhythm and then shock back to normal, with an ECG computed from the simulation as it runs.**

> [!IMPORTANT]
> **Educational simulation. Not a medical device.** It never reads your ECG, scans or health data, it gives no advice, and its tissue is idealised. See [what it is and is not](#what-it-is-and-is-not).

**[Try it in your browser](https://arrhythmia-lab.pages.dev)** (free, no install, nothing uploaded or tracked) · [How it works](#how-it-works) · [Run it yourself](#run-it-yourself) · [Full detail](docs/details.md)

[![The lab in a racing rhythm: a 3D heart with a wave circling it, a card reading 268 a minute and barely pumping, the Shock button lit, and the ECG strip below](docs/demo.gif)](https://arrhythmia-lab.pages.dev)

<sub>A recording of the live app in the racing rhythm, with the wave circling the heart and the ECG tracking it. It needs a browser with WebGPU (the graphics interface that lets a page use your graphics card).</sub>

The heart is rebuilt from one real CT scan, cut into [182,253 one-millimetre cubes](docs/details.md#numbers) that each run a published heart-cell model, and the whole thing runs live on your graphics card at 60 frames a second.

## What you can do

Start with the three-step card in the corner: tap the heart, break it, fix it.

- **Break it.** *Early extra beat*, *Make it race* (ventricular tachycardia, a wave circling the heart) or *Make it fibrillate* (the heart quivers and stops pumping).
- **Fix it.** *Shock* fires every cell at once, as a defibrillator does, so a circling or chaotic wave has nowhere left to go. Like a real AED it reads the rhythm first and refuses a steady one.
- **Read and hear it.** A card names the rhythm in plain words, with the medical name under it. Turn on *Sound* for a heartbeat made from the simulated muscle.
- **See the ECG.** One live strip, all 12 leads, and *Compare*, which sets real recorded ECGs beside the simulated one.
- **Learn and explore.** Five short lessons, two tissue sliders, a cut-away of the wall, slow motion, and a clip recorder.

Keys: **E** early beat, **R** race, **F** fibrillate, **S** shock, **B** one beat, **M** sound.

## How it works

```mermaid
flowchart LR
  A[CT scan heart] --> B[Muscle cubes with fibre direction]
  B --> C[Cell model on the GPU]
  C --> D[Voltage wave]
  D --> E[Drawn heart]
  D --> F[12 lead ECG]
  F --> G[Rhythm analyser and heart sounds]
```

| Part | Code | What it does |
|---|---|---|
| Cell model | [`src/model`](src/model) | The minimal ventricular cell model of Bueno-Orovio, Cherry and Fenton (2008), written from the paper |
| Solver | [`src/sim`](src/sim) | Passes current between neighbouring cubes on the GPU, with a test that no current is created or lost |
| ECG | [`src/ecg`](src/ecg) | Adds up the moving voltage as seen from nine electrode positions on an idealised body |
| Sound | [`src/audio`](src/audio) | Reads the ECG to name the rhythm and synthesises the beat in the browser |
| Lab | [`src/lab`](src/lab) | The break-it and fix-it moves, the beat sweep and the inducer |

It is a static site: no server, no account and no model call. The full method is in [docs/details.md](docs/details.md#how-it-works-in-plain-english).

## What it is and is not

It is a way to see and hear how a heart rhythm can go wrong and how a shock puts it right. It is not first-aid training: if someone collapses and is not breathing normally, call emergency services, start CPR and use an AED.

- Only the two lower chambers are simulated. There are no valves, blood, drugs or upper-chamber rhythm, so no P wave and no atrial fibrillation, the common kind.
- The ECG is qualitative: shapes and directions are right, the exact millivolts are not a measurement.
- Here every shock works and the steady beat always comes back. In a person a shock can fail, and CPR continues.
- The heart is one scan from a research set of people with heart failure, so it is not a textbook healthy heart.
- It has been tested in Chrome on one Mac only. Without WebGPU you get an explanation and a recorded clip.

The [complete list of limits](docs/details.md#what-it-is-and-is-not-in-full) has the rest.

## Run it yourself

You need Node 22 or later.

```sh
npm ci
npm run dev          # http://localhost:5173, needs a browser with WebGPU
npm test             # model, data, lessons, engine, ECG maths and rhythm analyser, no graphics card needed
npm run build        # a static site in dist/
```

[`npm test`](package.json) runs 464 unit tests. A further 176 browser tests run in real Chrome on a real GPU and are described in [docs/details.md](docs/details.md#run-it-yourself-in-full).

## Credits

Heart shape from [Strocchi et al.](https://zenodo.org/records/3890034) (CC BY 4.0). Recorded ECGs from [PTB-XL](https://physionet.org/content/ptb-xl/1.0.3/), the [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) and the [CU Ventricular Tachyarrhythmia Database](https://physionet.org/content/cudb/1.0.0/), via PhysioNet. The code is MIT. The data in `public/data/` keeps its own licences, listed in [NOTICE.md](NOTICE.md) and in [docs/details.md](docs/details.md#credits-and-licences).

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
