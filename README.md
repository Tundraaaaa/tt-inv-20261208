# Tiny Tapeout INV 20261208

[Wokwi circuit](https://wokwi.com/projects/482814944303722497) · [Project datasheet](docs/info.md) · [Build results](../../actions) · [Tiny Tapeout project](https://app.tinytapeout.com/projects/7625)

This Tiny Tapeout design demonstrates four independent inverters. The Wokwi circuit uses eight DIP switches as inputs and a common-cathode seven-segment display to show the outputs. The display is a visual test fixture, not a decimal digit decoder.

| DIP switch | Chip input | Logic | Chip output | Display segment |
| --- | --- | --- | --- | --- |
| 1–4 | `ui[0]`–`ui[3]` | Invert (`NOT`) | `uo[0]`–`uo[3]` | A–D |
| 5–8 | `ui[4]`–`ui[7]` | Pass through | `uo[4]`–`uo[7]` | E, F, G, DP |

For the first four channels, `uo[i] = !ui[i]`. For the last four channels, `uo[i] = ui[i]`. A high output lights the corresponding segment. The clock and reset inputs are not used by this combinational circuit.

## Try the simulation

1. Open the [Wokwi project](https://wokwi.com/projects/482814944303722497) and press Play.
2. With all switches OFF, A–D are lit and E, F, G, DP are dark.
3. Turn switch 1 ON to turn A off. Switches 2–4 similarly turn B–D off.
4. Turn switch 5 ON to light E. Switches 6–8 similarly light F, G, and DP.

The detailed explanation and test steps are in [docs/info.md](docs/info.md). The pin names and Wokwi project ID are in [info.yaml](info.yaml). GitHub Actions builds the chip layout and runs the Tiny Tapeout precheck; see the [latest Actions results](../../actions) for the current commit.
