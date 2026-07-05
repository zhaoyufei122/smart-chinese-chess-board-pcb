# Manufacturing Notes

## Contents

The `hardware/gerbers/` directory contains production outputs exported from EasyEDA Pro:

- `Gerber_TopLayer.GTL`
- `Gerber_BottomLayer.GBL`
- `Gerber_TopSilkscreenLayer.GTO`
- `Gerber_BottomSilkscreenLayer.GBO`
- `Gerber_TopSolderMaskLayer.GTS`
- `Gerber_BottomSolderMaskLayer.GBS`
- `Gerber_TopPasteMaskLayer.GTP`
- `Gerber_BoardOutlineLayer.GKO`
- `Gerber_DocumentLayer.GDL`
- `Gerber_DrillDrawingLayer.GDD`
- `Drill_PTH_Through.DRL`
- `Drill_PTH_Through_Via.DRL`
- EasyEDA fabrication helper files

## Board

- Approximate board size: 120 mm x 240 mm
- Board composition: one modular panel; six panels form the complete chess board
- Primary interfaces: magnetic switch inputs, RGB LED indicators, connectors, and supporting passive components

## Notes Before Fabrication

Open the Gerber and drill files in a Gerber viewer before submitting them to a PCB manufacturer. Confirm board dimensions, drill sizes, solder mask openings, connector orientation, and the panel tiling strategy used in the final chess board assembly.
