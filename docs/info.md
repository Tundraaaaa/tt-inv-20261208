# Tiny Tapeout INV 20261208

## How it works

This design has four independent inverters. Inputs `ui[0]` through `ui[3]` drive outputs `uo[0]` through `uo[3]` through NOT gates: `uo[i] = !ui[i]` for `i = 0..3`. The remaining inputs pass directly to the corresponding outputs: `uo[i] = ui[i]` for `i = 4..7`. The circuit is combinational; the clock and reset do not affect the outputs.

In the Wokwi test circuit, eight DIP switches feed the inputs. Outputs `uo[0]` to `uo[7]` connect to segments A, B, C, D, E, F, G, and DP of a common-cathode seven-segment display, in that order. A high output lights its segment. The display visualizes the eight output bits; this circuit is not a decimal-digit decoder, so some switch combinations will not look like numerals.

## How to test

1. Open the [Wokwi simulation](https://wokwi.com/projects/482814944303722497) and press the green Play button.
2. Set switches 1 through 8 to OFF. Segments A through D should be on (the four inverted zero inputs), while E, F, G, and DP should be off.
3. Turn switch 1 ON. Segment A should turn off while B, C, and D stay on. Return switch 1 to OFF and repeat with switches 2, 3, and 4 for segments B, C, and D.
4. Turn switch 5 ON. Segment E should turn on. Repeat with switches 6, 7, and 8 for F, G, and DP. These four outputs follow their switches without inversion.

For each of the first four channels, input 0 produces output 1 and input 1 produces output 0. For each of the last four channels, output equals input.

## External hardware

No external hardware is needed to run the Wokwi simulation; it includes the DIP switches and common-cathode seven-segment display. A physical external LED display requires suitable current limiting and electrical compatibility with the board outputs.
