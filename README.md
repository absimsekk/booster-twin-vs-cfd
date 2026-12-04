# Two-stage booster: digital twin vs CFD

One crank revolution of a two-stage reciprocating nitrogen booster, from 40 to 690 bar at 75 rpm,
computed twice: by its digital twin, a 0-D real-gas model, and by a transient 3-D CFD of the whole
machine. Both start from the same geometry, valves and heat-transfer inputs, so where they part, the
difference is what the 3-D model resolves. The machine is the LOGOS-YB690 booster of Logos Kimya.

## Introduction

<p align="center">
  <img src="media/twin-vs-cfd-temperature.gif" alt="Temperature fields of the two-stage booster and the zone temperatures, digital twin vs CFD" width="100%">
  <br><em>Temperature over one crank revolution. Top: the CFD fields, whole machine in the centre, stage 1 left,
  stage 2 right. Bottom: zone mean gas temperature, digital twin vs CFD, with a cursor at the current crank angle.</em>
</p>

## The two models

- **Digital twin.** Each cylinder and the interstage volume is one well-mixed zone with real-gas
  (Peng-Robinson) mass and energy balances, spring-mass-damper ball check valves and a wall heat-loss
  coefficient. Ten crank cycles solve in seconds on a laptop, so it also runs in reverse as an
  inverse-design tool. It is the physics core of the [LOGOS-YB690 Booster](https://github.com/astralisxx/logos-yb690-booster)
  desktop simulator.
- **CFD.** Transient 3-D OpenFOAM simulation with both cylinders and their moving pistons, the four
  check-valve bodies and the interstage pipe in one domain. Real-gas nitrogen with dense-gas transport
  properties; valve dynamics and wall heat transfer act as boundary conditions. Details in
  [Reciprocating compressor CFD](https://github.com/astralisxx/reciprocating-compressor-cfd).
- **One configuration.** For this comparison the twin is run with the CFD's valve law, port and
  valve-body volumes and wall heat-transfer inputs, and the CFD starts from the twin's state.

## Results

<p align="center">
  <img src="media/twin-vs-cfd-pressure.gif" alt="Pressure fields of the two-stage booster and the zone pressures, digital twin vs CFD" width="100%">
  <br><em>Pressure: the CFD fields and the zone pressures of stage 1, the interstage pipe and stage 2.</em>
</p>

<p align="center">
  <img src="media/twin-vs-cfd-streamlines.gif" alt="Streamlines through the two-stage booster and the stage mass flows, digital twin vs CFD" width="100%">
  <br><em>Instantaneous streamlines where the gas moves faster than 0.45 m/s, and the stage mass flow
  (suction positive, discharge negative). The interstage pipe carries lines only while gas is transferred.</em>
</p>

The three slides as one video (1080p, 38 s): [media/twin-vs-cfd-slides-1080p.mp4](media/twin-vs-cfd-slides-1080p.mp4).

## Conclusions

- The zone pressures follow the twin closely: stage 1 and the interstage pipe agree to about 1 bar on
  average over the cycle. The larger gaps sit at the valve events, where the CFD valves open 4 to 6
  degrees of crank angle earlier.
- The CFD gas runs hotter: the zone mean temperatures are 13 to 16 K above the twin's over the cycle,
  and the stage-1 peak is 407 K against 383 K. Resolving the gas film at the cylinder wall lowers the
  effective heat loss that the twin lumps into one coefficient.
- Stage 1 draws 15.6 % more gas per cycle in the CFD (23.6 against 20.4 g/min), consistent with the
  earlier single-stage CFD, where the heat exchange also stayed in the wall boundary layer.
- The streamlines show how the stages hand gas over. While the stage-1 discharge and stage-2 suction
  valves are both open, one continuous path runs from the stage-1 cylinder through the pipe into
  stage 2. Just before that, only the stage-2 suction valve is open and the pipe drains into stage 2
  from one end.
- The CFD cycle shown is the second after the twin's state. Stage 1 is close to periodic; stage 2 is
  still settling (its gas mass changes by about 3 % per cycle), so the stage-2 and delivery numbers
  are not final.

## Related work

[Reciprocating compressor CFD](https://github.com/astralisxx/reciprocating-compressor-cfd) (the CFD on its own),
[LOGOS-YB690 Booster](https://github.com/astralisxx/logos-yb690-booster) (the digital twin as a desktop simulator),
[High-pressure check valves](https://github.com/astralisxx/check-valve-cfd) and
[Compressor heat transfer](https://github.com/astralisxx/compressor-heat-transfer) (the valve and wall heat-transfer inputs).

## Source and copyright

This repository holds only this page and its media. The CFD case, the digital-twin source and the
models are private.

Copyright (c) 2026 Ahmet Berkay Şimşek. All rights reserved. The figures and animations may not be
reused without permission.
