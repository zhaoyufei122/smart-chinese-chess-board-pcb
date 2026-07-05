# Smart Chinese Chess Guidance Board PCB

An open hardware PCB package for an interactive Chinese chess board designed for elderly entertainment and assisted play.

The full board is assembled from six identical PCB panels. Each panel provides a matrix of magnetic switch sensing points and RGB LED indicators. In the complete system, chess pieces carry magnets so the embedded controller can detect lift/drop events from the standard initial board layout, highlight legal moves and capture positions with green light, and warn invalid decisions with red flashing feedback and audio prompts.

## Project Scope

This repository contains the PCB fabrication package and media assets for one modular panel.

- Six panels are tiled together to form the complete Chinese chess board.
- Magnetic switch inputs detect whether a piece is present at each board position.
- RGB LEDs are intended for PWM-driven move guidance and error feedback.
- The design package includes Gerber and drill outputs generated from EasyEDA Pro.

## Repository Layout

```text
hardware/
  gerbers/      Fabrication-ready Gerber, drill, solder mask, silkscreen, and board outline files
media/
  demo.mp4      Demonstration/application video
  pcb-top-render.png
docs/
  manufacturing-notes.md
```

## PCB Details

- EDA tool: EasyEDA Pro
- Export timestamp: 2023-09-18 16:59:05
- Panel size: approximately 120 mm x 240 mm
- Layer count: 2-layer PCB
- Fabrication outputs: copper layers, solder masks, silkscreen, paste mask, board outline, drill drawing, and plated through-hole drill files

## Intended System Behavior

1. The board is reset by placing all pieces in the standard Chinese chess starting layout.
2. When a piece is lifted, the controller infers the selected piece from the current board state.
3. RGB LEDs highlight legal destinations and capture options.
4. Invalid moves or excessive move steps are indicated with red flashing feedback.
5. Audio prompts provide additional guidance for elderly users.

## Manufacturing

The fabrication files are in `hardware/gerbers/`. Review them with a Gerber viewer before ordering PCBs. The original editable EasyEDA project file is not included in this initial release; this repository currently publishes the fabrication-ready outputs and project media.

## License

This hardware design is released under the CERN Open Hardware Licence Version 2 - Permissive. See `LICENSE`.
