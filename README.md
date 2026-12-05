# Acoustic design of a conference room

Interior acoustic design of a 7.5 × 11.5 m conference room so that speech intelligibility stays above 90 % in every seat. A second piece of work characterises the sound absorption of auditorium seats and upholstery fabric from laboratory measurements.

| | |
|---|---|
| **Date** | June – July 2022 |
| **Course** | Acústica (66.67 / 86.57), Universidad de Buenos Aires (FIUBA), 1st semester 2022 |
| **Type** | Course project and lab report (pair) |
| **Authors** | Galileo Cofone Polack, Federico Glimberg |
| **Teachers** | Nilda Vechiatti, Pablo Gómez |

## Academic objective

Apply room-acoustics design criteria to a real case: choose the room dimensions to avoid modal problems, then design the interior treatment to control reverberation and reach the speech-intelligibility target.

## What was done

### 1. Conference room design

**Stage 1: room height (Bonello criterion).**
- Width (7.5 m) and length (11.5 m) were fixed. The height was chosen so that the modal density per third-octave band grows steadily, between the lowest room mode and the Schroeder frequency.
- Several heights were tested; 3.35 m satisfies the criterion. That gives V ≈ 289 m³ and room for 72 people, laid out in the plan.
- The low-frequency response was cross-checked with an online room-mode calculator against DIN 18041 for speech.

**Stage 2: reverberation control and intelligibility.**
- **Target reverberation time** per octave band for speech, from Knudsen's curves, turned into equations as a function of volume.
- **Treatment:** choice of surfaces and materials (for example upholstered seats and solid wooden doors). Their absorption coefficients were combined into the room's equivalent absorption area. The reverberation time was then computed with Sabine's formula and iterated towards the target.
- **Intelligibility (Peutz):** articulation loss of consonants %ALcons and intelligibility IL % = 100 − %ALcons at 2 kHz, as a function of the talker–listener distance, using the critical distance of the room.

**Result.**
- Mean absorption coefficient ≈ 0.20, room constant ≈ 80 m², critical distance ≈ 1.9 m.
- %ALcons ≈ 6.5 % even in the last rows, so **IL ≈ 93.5 % in the whole audience**, above the 90 % target.

### 2. Lab report: acoustic properties of materials

From standard measurements on a batch of 20 auditorium seats:
- Equivalent sound-absorption area of the seats, occupied and unoccupied, from reverberation-chamber measurements (IRAM 4065).
- Absorption coefficient of the upholstery fabric from Kundt-tube measurements, 100–5000 Hz.
- Comparison of the conditions, and use of the data in a room design.

## Tools

Room-acoustics design criteria (Bonello, Knudsen, Sabine, Peutz) · spreadsheets for the absorption and reverberation calculations · AMROC room-mode calculator

## Private materials

The reports are built on the course's project template, so they stay in a private companion repository (`room-acoustics-conference-hall-private`):

```
room-acoustics-conference-hall-private/
├── informes-finales/         final project report and approved lab report (Spanish)
├── versiones-y-borradores/   stage-1 report, earlier versions, corrected drafts
├── planillas/                calculation spreadsheets
└── guias-catedra/            project and lab handouts of the course
```

The reports, drafts and spreadsheets can be requested by email: **gcofone@fi.uba.ar**. The course handouts are not shared.

## About this repository

Claude (Anthropic's AI assistant) may appear in this repository's contributor list because it was used in 2026 to organize the files and prepare them for GitHub. The project work itself was done by the authors listed above.
