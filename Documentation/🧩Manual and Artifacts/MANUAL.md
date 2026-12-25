# Manual: Spectrum instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 28 spectrum analysers for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The spectrum analyser must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: HPE4411A, N9340B, N9342CN.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Spectrum/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the analyser in the OS Instruments tab.

> **CAUTION:** Check the input level before you connect a signal.

2. Open the touch panel.
3. Set the center frequency and the span on the FREQUENCY tab.
4. Set the reference level and the attenuation on the AMPLITUDE tab.
5. Set the resolution and video bandwidth on the BANDWIDTH tab.
6. Push GET ALL TRACES on the DATASET tab.
7. Read the markers on the MARKERS tab.

## Screen description

The tabs are DATASET, AMPLITUDE, BANDWIDTH, FREQUENCY, MARKERS, TRACES and SETUP.

![The N9340B panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-N9340B.png)

*The N9340B panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

![Also a template with no unit: the FREQUENCY tab of the N9340B panel.](../%F0%9F%93%B8Shots/panel-N9340B-frequency.png)

*Also a template with no unit: the FREQUENCY tab of the N9340B panel.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A control does not act on an HPE4411A or N9342CN | Those tables declare 28 commands, so KOMAND must borrow other names from the N9340B table | Read the error queue, then use raw SCPI |
| Averaging settings return -171 | The trace number is in the middle of the header | Use the table form `:SENSe:AVERage:TRACe<n>:COUNt` |
| A command has no manual entry | Some rows come from the vendor PC software and are marked so | Read the command note before you send it |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- HPE4411A, N9340B and N9342CN have `.komand` tables. The other models borrow the N9340B table.
- The range figures in the `.gui` files come from data sheets. The files mark them as unverified.
- The N9340B debug commands answer with a binary frame.
