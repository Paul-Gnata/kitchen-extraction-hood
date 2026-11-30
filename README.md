# Kitchen Extraction Hood

A custom kitchen extraction hood designed in SolidWorks. It uses a 3D-printed radial fan and volute, driven by a 48 V DC motor with speed control and RPM readout.

<table>
  <tr>
    <td width="33%"><img src="images/cad-volute.jpg" alt="Volute and fan housing in SolidWorks"></td>
    <td width="33%"><img src="images/assembly.jpg" alt="Fan unit and electronics during assembly"></td>
    <td width="33%"><img src="images/installed.jpg" alt="Fan unit installed in the kitchen"></td>
  </tr>
  <tr>
    <td>Volute and fan housing in SolidWorks.</td>
    <td>Printed parts and electronics during assembly.</td>
    <td>Fan unit installed, with the RPM display.</td>
  </tr>
</table>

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
