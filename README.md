# bonanzaEnclosure

Editable three-piece enclosure for the bitaxeBonanza 1004x and bonanzaDisplay v3.1. Clone or download the whole repository and keep the folder structure intact. All three SolidCraft assembly links are relative.

![Cutaway showing the main PCB and display seated in the enclosure](Bonanza-Fit.png)

| Purpose | File |
| --- | --- |
| Edit the enclosure in SolidCraft | [Parametric model](Bonanza-Parametric.sc) |
| Inspect the fit with both boards | [Assembly](Bonanza-Fit.scasm) |
| Download the complete case | [Enclosure STEP](STEP/Current/Bonanza-Enclosure.step) |
| Download individual parts | [Base](STEP/Current/Bonanza-Base.step) · [Left lid](STEP/Current/Bonanza-Left-Lid.step) · [Right lid](STEP/Current/Bonanza-Right-Lid.step) |

The STEP files and fit report are snapshots. After changing the enclosure, export the updated parts to `STEP/Current/` and repeat the clearance checks before using the results below.

## Fit assembly for 1004x and display v3.1

Open [Bonanza-Fit.scasm](Bonanza-Fit.scasm) to inspect the editable enclosure with the two KiCad exports from December 24, 2026. Hide **Left lid** to get the [cutaway view](Bonanza-Fit.png). The **Analysis** folder has six saved sections. Use a top view for 01, 05 and 06, and a front view for 02 through 04.

The enclosure links to [Bonanza-Parametric.sc](Bonanza-Parametric.sc). The boards link to [bitaxeBonanza-1004x](STEP/Electronics/bitaxeBonanza-1004x.step) and [bonanzaDisplay v3.1](STEP/Electronics/bonanzaDisplay-v3.1.step). The assembly also stores their geometry locally. To refresh a board, replace its STEP file here with a new KiCad export using the same origin and filename. After changing any source, use **Update Links** in the assembly, recheck the fit and save. The three components are grounded at their measured positions. Recheck placement after changing the supports, face angle or STEP origins.

The main PCB sits on the four tray supports with all eight hole centers aligned. The display PCB is centered at 3.5° against the lid stops. The clearance revision keeps both placements and the original outside dimensions. All measurements below are nominal.

| Section | What to check | Result |
| --- | --- | --- |
| 01 | Cooling assembly | The nearest lid clearance is 0.490 mm at the heatsink and 0.633 mm at the fan housing. |
| 02 | Mounting seats | The main PCB underside rests at Z = −3.600 mm. |
| 03 | OLED flex | A 62 mm wide relief behind the bezel clears the bend by 0.367 mm on both sides. The OLED glass still clears the lid by 0.200 mm. |
| 04 | SW2 button | Shortening the upper left hook from 3.5 to 3.0 mm leaves a 0.430 mm gap at the switch terminal. |
| 05 | SW3 wheel | The inner recess clears both encoder solids by 0.440 mm and leaves 1.4 mm of sidewall at the recess. The exterior slot is unchanged. |
| 06 | U9 | The package gap increased from 0.061 to 0.561 mm. The nearest lead clears the seat by 0.572 mm. |

To adjust the cuts, open **Model → Parameters → Electronics clearance**. `FlexRelief` and `FlexWidth` control the channel under the roof. `EncoderDepth`, `EncoderReach` and `EncoderHeight` control the wheel recess. `U9Relief`, `U9Width`, `U9Drop` and `U9Offset` control the rear right seat notch. The existing `LeftHook` parameter is under **Display supports**. The six sections stay at the original inspection coordinates when parameters change.

SolidCraft checked all 818 closed bodies and found **zero overlaps between the three components**. No pairs were skipped. The 4 overlaps inside the main STEP and 9 inside the display STEP are unchanged. See the [pair list and STEP warnings](Electronics/Bonanza-Fit-checks.json). SolidCraft flags five imported body definitions for repair before direct modeling. The fit check uses the supplied geometry, without cable flex, switch travel or manufacturing tolerances.

## Editable enclosure

Open [Bonanza-Parametric.sc](Bonanza-Parametric.sc) and choose **Model → Parameters**. Filter to **Favorites** for the ten most common controls. For example, changing `Span` from 92.5 to 98 mm widens the tray and both lid halves together. The display opening keeps its own width.

| To change | Parameters | What follows |
| --- | --- | --- |
| Outside size | `Span`, `Depth`, `LidHeight`, `TrayHeight` | The seam stays centred. The mounting seats and tabs follow their corners. |
| Wall thickness | `Wall`, `FloorGauge` | The inner cavity, lock pads and display supports follow the walls. |
| Display | `FaceTilt`, `ScreenWidth`, `ScreenHeight` | The bezel, pocket, supports and side openings use the sloped face as their reference. |
| Mounts | `MountInset`, `ThreadBore`, `HeadBore`, `BoardHole` | The lid pilots align with the screw access holes. The board pilots have a separate diameter and offset. |
| Ventilation | `CellFlat`, `CellPitch`, `RowPitch`, `VentLength`, `VentWidth` | Both side grilles share a pattern. Floor vents use a separate pattern. |
| Six dovetails | `FitGap`, `EndPlay`, `KeyDepth` | FitGap adds lateral clearance per side. The original setting is 0 mm. EndPlay controls extra socket depth. |

Each parameter has a description. The **Derived geometry** group contains formulas used by the sketches. Edit the driving dimensions in the other groups to keep those relationships intact. Use the 12 history folders to find individual features. The lid is built in one piece and split before the keys and sockets are formed.

The model contains three native bodies, 87 timeline features and 26 fully constrained sketches. It has no STEP dependencies. The wheel slot uses fitted splines, with less than 0.001 mm deviation at the sampled points. The default design and three parameter variations rebuilt as three closed bodies. Electronics fit and print tolerances require separate checks after edits.

The origin is on the rear edge of the tray rim at the lid seam. X points toward the display, Y toward the wheel and Z toward the roof. To overlay the default parts on the original main assembly, translate them by **(−37.887288, 3.712705, 4.660690) mm** without rotation.

## Board sources

The unmodified KiCad STEP exports come from [bitaxeBonanza](https://github.com/bitaxeorg/bitaxeBonanza) (1004x) and [bonanzaDisplay](https://github.com/bitaxeorg/bonanzaDisplay) (v3.1). Both board projects use the [CERN Open Hardware Licence v2, Strongly Reciprocal](STEP/Electronics/LICENSE). The fit report records the SHA-256 hashes of the exact files used.
