# Kitchen Extraction Hood

A custom kitchen extraction hood designed in SolidWorks. It uses a 3D-printed radial fan and volute, driven by a 48 V DC motor with speed control and RPM readout.

**Status:** v3 in progress, planned to be finished by the end of 2026. The v3 fan comes out of the CFD campaign described [below](#v3-cfd-of-the-fan). The final variant will be printed and tested on the bench. Earlier iterations are kept locally and not tracked here.

## Build log

<table>
  <tr>
    <td width="33%"><img src="images/log/2025-05-impeller-print.jpg" alt="First printed impeller, May 2025"></td>
    <td width="33%"><img src="images/log/2025-08-installed.jpg" alt="v1 installed, August 2025"></td>
    <td width="33%"><img src="images/log/2026-06-cad-front.jpg" alt="v2 CAD, front view, June 2026"></td>
  </tr>
  <tr>
    <td><b>May 2025</b>: the first printed impeller.</td>
    <td><b>Aug 2025</b>: v1 installed in the kitchen, with the voltage meter on the side.</td>
    <td><b>Jun 2026</b>: v2 in SolidWorks. Same volute, reprinted impeller, and the rear gearbox replaced by a DC motor.</td>
  </tr>
  <tr>
    <td><img src="images/log/2026-06-cad-back.jpg" alt="v2 CAD, back view with DC motor"></td>
    <td><img src="images/log/2026-09-bench.jpg" alt="v2 assembly, September 2026"></td>
    <td><img src="images/log/2026-09-installed.jpg" alt="v2 installed, front view, September 2026"></td>
  </tr>
  <tr>
    <td><b>Jun 2026</b>: v2, back view. The DC motor support is optimised around the constraints set by the existing holes on the volute.</td>
    <td><b>Sep 2026</b>: v2 assembly with the DC motor.</td>
    <td><b>Sep 2026</b>: v2 installed, front view.</td>
  </tr>
</table>

## v3: CFD of the fan

The v3 impeller and volute were defined with a steady CFD campaign (20–26 November 2026):
- **Setup:** OpenFOAM `simpleFoam`, frozen-rotor MRF, k–ω SST, snappyHexMesh.
- **Scope:** a baseline and five variants, 24 operating points.
- **Target:** the highest fan static pressure at 4070 rpm around 300 m³/h. The fan has to fit inside the hood envelope and blow through the Ø80 mm hole in the wall.

<img src="images/cfd/midplane-velocity.png" alt="Velocity magnitude on the mid blade-passage plane: baseline, variant 1, variant 2">

*Velocity magnitude on the mid blade-passage plane at 300 m³/h: baseline, variant 1, variant 2.*

Variant 2 is the final design. Compared with the baseline it has:
- a curved shroud, and the nozzle reaching 3.5 mm into the impeller eye instead of 1.0 mm;
- a nozzle radial gap of 0.6 mm instead of 1.0 mm;
- blade trailing edges thinned from 2.0 to 1.2 mm;
- a tongue nose radius of 7.5 mm instead of 4 mm.

Two more variants were computed and discarded: one with a nozzle labyrinth and tongue fins, one with splitter blades.

| At 4070 rpm | Baseline | Variant 2 (final) |
|---|---|---|
| Fan static pressure at 300 m³/h | −7.5 Pa | 66.8 Pa |
| Total efficiency at 300 m³/h | 49.1 % | 62.9 % |
| Free-discharge flow rate | 297.6 m³/h | 320.3 m³/h |
| Speed needed for 400 m³/h (boost) | 5470 rpm | 5083 rpm |

<img src="images/cfd/fan-curves.png" alt="Fan curves of all variants at 4070 rpm">

*Fan curves at 4070 rpm. Left: total-pressure rise of every computed point. Right: fan static pressure between 280 and 320 m³/h; open circles mark free discharge.*

<img src="images/cfd/energy-budget.png" alt="Energy budget at 300 m³/h per variant">

*Where the shaft power goes at 300 m³/h, per variant.*

**Limits:**
- The results are not yet validated on the bench.
- The steady frozen-rotor model fixes one blade position relative to the tongue.
- The mesh has no prism layers, and there is no mesh-independence study.

The acceptance check is the measured fan static pressure near 300 m³/h. It should be within 10–15 % of the computed 67 Pa.

## What's inside

| Folder / file | Content |
|---|---|
| `ASSY_kitchen.SLDASM` | Top-level assembly: hood installed in the kitchen (stove furniture, wall, ducting) |
| `ASSY_volute.SLDASM` | Fan unit: impeller, upper/lower volute housing, inlet nozzle, outlet adapter |
| `ASSY_motor.SLDASM` | Motor sub-assembly |
| `[3DP] *.SLDPRT` | 3D-printed fan and housing parts |
| `hood/` | Aluminium base plate and the driving dimensions (`equations.txt`) |
| `dcEngine/` | 48 V DC motor, controller, Meanwell S-400-48 power supply and their printed enclosures |
| `electrical/` | Power regulator, RPM meter box, switch, connectors (XT60, GX12, C14), relay socket |
| `pipings/` | Intake pipe and straight inlet/outlet sections used for CFD |
| `CFDs/` | Volute geometries prepared for CFD (v1–v3, with and without mid blades) |
| `furnitures/` | Kitchen furniture used for fit checks |
| `inserts/` | M3/M4 heat-set threaded inserts |

## Naming convention

- `[3DP]`: part meant to be 3D printed
- `[ENG]`: motor/drive component
- `[ELC]`: electrical component
- `[Al]`: aluminium part
- `[CFD]`: geometry used only for flow simulation
- `ASSY_`: assembly

## Notes

- CFD meshes (`CFDs/*.STL`, 60–80 MB each) are not tracked: re-export them from the matching `.SLDPRT`.
- Older design iterations (`[SUPERSEEDED]/`) and the slicing queue (`2bSliced/`) are kept locally only.
- Commercial components (power supply, connectors, relay, DC motor) are vendor or community models, included only to complete the assemblies.

Author: Paolo Gnata
