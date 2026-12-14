# Concept animation: digital twin of an automotive body shop

A 40-second 3D animation that shows the framework from my M.Sc. thesis on a car body line.

![Digital twin flags weld robot R2](preview.jpg)

Video: [digital-twin-body-shop.mp4](digital-twin-body-shop.mp4) (720 x 900, 40 s)

## What you see

The physical line is in front and its digital twin runs behind it as a cyan wireframe. Bodies move through a robot welding cell, a paint booth and a vision gate.

The twin works in four steps:

1. Mirror. Every body, robot and signal on the line has a copy in the twin.
2. Watch. A model compares each signal with its normal range. Here it tracks the weld current of robot R2.
3. Predict. When the current starts to creep up, the twin sees the trend before it crosses the limit.
4. Act. The twin holds the next body at the vision gate for a re-check and calls maintenance for R2.

These steps follow the three parts of the thesis framework: real-time data integration, predictive quality assurance and adaptive quality control.

## What it is and what it is not

- It is a concept visual of the framework in this repo.
- It is not a working digital twin and not based on a real plant. All numbers on screen (takt time, weld current, body counts) are synthetic.
- The thesis itself is a qualitative study (thematic analysis of research from 2024 to 2026). It did not build or test software.

## Files

| File | What it is |
|---|---|
| `digital-twin-body-shop.mp4` | The rendered video |
| `digital-twin-animation.html` | Source of the animation (three.js 0.128). It was made to run as a Claude artifact, so the save-video button only works there. Opened directly in a browser, the animation itself plays. |
| `preview.jpg` | Still frame from the alert scene |
