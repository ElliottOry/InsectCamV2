# InsectCam V2

A wireless camera that weighs 0.927 g with its battery. I designed, etched and assembled it at the University of Washington's Autonomous Insect Robotics Lab for a collaborator's insect field research. This repo holds the hardware design.

![InsectCam on a penny](img/penny.jpg)

*The finished module on a penny. The battery is the round part at the bottom.*

![Copper layer of the board](img/copper.png)

*Copper layer, drawn from the file I etched.*

## The board

| | |
|---|---|
| Size | 16.8 x 8.2 mm before folding |
| Layers | One copper layer on flex, no vias |
| Tightest routing | 0.08 mm traces and about 0.03 mm gaps under the camera, as drawn |
| Camera | Himax HM01B0, 16-ball package, 160x120 frames |
| Radio and processor | ES2832AA2 module (nRF52832) |
| IMU | ICM-42688-P |
| Regulator | TCR3UM33A, 3.3 V |
| Power switch | RR122 magnetic switch |

## How the camera connects

The nRF52832 has no parallel camera port, so the HM01B0 runs in 1-bit serial mode and the nRF52832 reads it as an SPI slave. The camera's line valid signal is active high and SPI chip select is active low, so one NPN transistor (Q2) inverts it.

| Signal | nRF52832 pin | Purpose |
|---|---|---|
| D0 | P0.20 | Pixel data, 1 bit per clock |
| PCLKO | P0.07 | Pixel clock, used as the SPI clock |
| HSYNC | P0.06 | Inverted line valid, used as chip select |
| VSYNC | P0.08 | Frame valid |
| MCLK | P0.18 | Clock to the camera |
| SDA, SCL | P0.05, P0.00 | Camera setup over I2C |

The IMU has its own I2C bus on P0.02 (SDA) and P0.28 (SCL).

## How I built it

1. Covered the copper lightly in Sharpie.
2. Removed the ink with a laser wherever copper had to go.
3. Etched the exposed copper in ferric chloride and cleaned the board with isopropyl alcohol.
4. Placed the camera by hand and reflowed it on a hotplate.
5. Hand-soldered everything else under a microscope, including the 0201 parts.
6. Set the lens focus with a 365 µm spacer made from three glued FR4 sheets. I tried heights from 250 to 400 µm and compared how sharp ceiling tile lines looked in each frame.
7. Folded the board into its final shape.


## Files

- `himax_integration_5.kicad_pro`: open this one in KiCad 10
- `output/himax_integration_5-F_Cu_thicktraces.dxf`: the copper layer I etched
- `output/himax_integration_5-Edge_Cuts_thicktraces.dxf`: the matching outline
- `output/lens_platform.dxf`: lens spacer outline
- `libs/`: symbols and footprints used by the project

## Credits

Yash Talwekar in the lab sketched the folding approach, and I had help with some of the Bluetooth work from Ritesh Tekriwal.
