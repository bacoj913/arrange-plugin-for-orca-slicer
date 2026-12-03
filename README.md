# Arrange by Height for OrcaSlicer

An OrcaSlicer plugin that arranges build plates by object height. It adds an **Arrange**
tab to the top bar, next to Prepare and Preview.

![The Arrange by Height tab](docs/tab-preview.png)


- **Tallest objects in the center.** Shorter objects are placed around them. Once the short
  objects are finished, the upper layers only visit the center of the plate, so travel moves
  are short.
- **Object list from shortest to tallest**, per plate. With print sequence **By object**,
  OrcaSlicer prints in object list order, so tall objects print last.
- **Spacing**: Auto, or a fixed distance in mm.
- **Layout**: Compact (packed around the tallest object), Rows (rows along X, tallest row
  in the middle; best for bedslingers) or Grid (equal cells, tallest objects in the center
  cells).
- **Plates**: the selected plate only, every plate with objects kept on their plate, or
  every plate regrouped so objects of similar height share a plate.
- **Layer height**: Adaptive layer height (Quality / Speed slider) and Smooth (Radius
  slider, Keep min) for every arranged object, as in the Variable Layer Height tool.
- **Save to** the project file (a backup is kept) or a new file.
- **Align to Y axis**: turns long objects so their long side runs along Y, for bedslinger
  printers such as the Bambu Lab A1. Auto turns it on when the printer structure is i3, as
  OrcaSlicer's own arrange does.
- **Preview** of every plate after arranging, colored by height.

![Compact and Grid layouts; numbers are object heights in mm](docs/layout-preview.png)

## How It Works

The OrcaSlicer plugin API can read the model but cannot move objects or change plates. The
plugin therefore:

1. Exports a copy of the open project, unsaved changes included.
2. Arranges the copy.
3. Writes it over the project file, or to a new file.

The open window is not updated: the plugin then offers to open the result in OrcaSlicer.

## Requirements

An OrcaSlicer build with the **File > Plugins** menu (the Python plugin system). The plugin
uses only the Python standard library.

## Install

1. Download [`arrange_by_height/arrange_by_height.py`](arrange_by_height/arrange_by_height.py).
2. In OrcaSlicer, open **File > Plugins**.
3. Click the arrow next to **Browse plugins**, then **Install local plugin**.
4. Select `arrange_by_height.py`.
5. Check **Activate** for **Arrange by Height**.

To install by hand instead, copy the file to `orca_plugins/arrange_by_height/` in the
OrcaSlicer data folder:

| System | Data folder |
|---|---|
| Windows | `%APPDATA%\OrcaSlicer` |
| macOS | `~/Library/Application Support/OrcaSlicer` |
| Linux | `~/.config/OrcaSlicer` |

## Use

1. In **Prepare**, select the plate to arrange.
2. Click the **Arrange** tab in the top bar.
3. Choose the settings, then click **Arrange**.
4. On the first run, OrcaSlicer asks to allow the plugin to write files. Allow it.
5. After arranging, the plugin asks **Open the arranged project now?** Click **Yes** to
   open it in OrcaSlicer, or **No** to check the preview first and click **Open Project**
   under the result later.
6. Close the window that still shows the project before arranging, without saving.
   Saving it would write the old layout over the arranged file.

OrcaSlicer opens the file in a new window. With **Preferences > Allow only one OrcaSlicer
instance** on, it opens it in the current window instead. The first time, OrcaSlicer asks
to allow the plugin to start a program (OrcaSlicer itself, to open the file); allow it.

The settings are saved for the next run. If the tab is not shown, check **Preferences >
General > Plugins > Visible plugin pages**: further plugin tabs collapse into a dropdown on
the last plugin tab.

### Spacing

| Setting | Gap between objects |
|---|---|
| Auto, print sequence By layer | 2 mm; 12 mm with normal supports; 24 mm with tree supports on the plate |
| Auto, print sequence By object | extruder clearance radius (4 mm when every object is lower than the nozzle height) |
| Manual | the value entered, in mm |

These are the same rules OrcaSlicer's own Auto Arrange uses: brims may overlap, so they
do not add to the gap. Supports of type "manual" only count for a part with painted supports
or a support enforcer, since without them none are printed (OrcaSlicer counts them anyway).
A plate with its own print sequence uses that print sequence. With **Skirt type: Per
object**, the skirt also fits between objects.

### Nesting

**Nest by outline** (on by default) packs parts by their outline seen from above, not their
bounding box, so a narrow part fits beside the wide end of another and L shapes stack into
each other's corner. When the tallest-in-the-middle layout leaves parts over on a plate, the
plate is packed as tightly as possible instead (the result says which plates):

- identical parts facing the same way are stacked into chains, each nested into the corner
  of the one before (key levers, brackets);
- identical parts facing opposite ways are paired so they interlock;
- the parts and groups go into the lowest free spot, then the leftmost, trying several
  orders for a few seconds.

**Allow 180° turns** (off by default) lets the packing turn a part by half a turn. Infill
lines keep their directions, so strength does not change.

### Edge Margin

| Setting | Room between the bed edge and the objects |
|---|---|
| Auto | 1 mm (5 mm printing by object) + skirt (skirt distance + skirt loops x first layer line width) + brim, as OrcaSlicer's arrange |
| Manual | the value entered, in mm |

Use Manual for more room, for example to keep parts away from an edge where first layer
adhesion is poor.

With Auto, a part that nearly fills the bed gets the margin back, down to the room its skirt
needs, as OrcaSlicer's arrange does. Manual keeps the margin entered. Only the parts being
arranged are checked: with **Current plate only**, parts on other plates are not.

### Tops

| Setting | Effect |
|---|---|
| Give small tops company | **All plates, regroup by height**: after grouping by height, the tallest part of a plate is moved or swapped to another plate when that lowers the estimated print time. A part whose top layers print alone is slowed down for the minimum layer time, and small tops can still droop or blob from the heat. |
| Large flat tops at the outside | Parts with 1000 mm² or more of flat upward surface (tops and steps) are placed last: away from the tall parts (Compact), in the outer rows (Rows) or the outer cells (Grid). The nozzle then spends its long passes over large tops away from the tall, thin parts. |

In every plate mode, the result lists the parts whose top layers print alone and are slowed
for cooling, with the height range, for example "Plate 2: Pipe 94, 86.2 to 94.0 mm (38
layers)". With **Current plate only** or **All plates, objects stay on their plate**, move
one of them to a plate with a part of similar height, or regroup.

### Align to Y Axis

| Setting | Effect |
|---|---|
| Auto | on when the printer structure is i3 (bedslinger), off otherwise |
| On | always turn long objects along Y |
| Off | keep each object's rotation |

On a bedslinger the bed moves in Y. A part whose long side runs along Y is pushed along its
length, so it is less likely to wobble or come loose. An object is turned a quarter turn
about its own vertical axis when its depth is less than 0.81 of its width (OrcaSlicer's
0.66 axis ratio). Unlike OrcaSlicer, which turns by the long axis of the outline and can
leave an L shape or a part with a slanted end at an odd angle, only quarter turns are used,
so parts keep their straight edges and pack well.

Align to Y axis reads the object geometry from the project file, so it takes longer on
projects with large meshes.

### Layout

| Layout | Placement | Use for |
|---|---|---|
| Compact | tallest object in the center, shorter objects packed around it | mixed parts |
| Rows | rows along X, tallest row in the middle, tallest object in the middle of each row | bedslingers: the bed moves in Y, so it moves less between parts in a row |
| Grid | equal cells, tallest objects in the center cells | many similar parts |

### Layer Height

| Setting | Effect |
|---|---|
| Adaptive layer height | thin layers on shallow slopes, thick layers on steep walls |
| Quality / Speed | 0 = thinnest layers (quality) to 1 = thickest layers (speed); default 0.5 |
| Smooth | evens out sudden changes in layer height |
| Radius | 1 to 10 layers; larger is smoother; default 5 |
| Keep min | smoothing never makes a layer thicker than before |
| Same layers for all objects on a plate | one profile per plate (on by default) |

These use the same algorithms as **Adaptive** and **Smooth** in OrcaSlicer's Variable Layer
Height tool, with the layer height, first layer height, and min / max layer height from your
printer and process settings (and each object's own layer height, if set). They apply to
every object that is arranged: on **Current plate only**, the objects on that plate.
Height range modifiers keep their layer height.

**Same layers for all objects on a plate** gives every object on the plate one profile,
with the finest layer any of them needs at each height, as the Variable Layer Height tool
does with **Each separately** off. OrcaSlicer prints a plate layer by layer: when each
object has its own profile, their layers fall at different heights, so the plate gets many
more layers. Each extra layer adds a layer change, and short layers trigger the minimum
layer time for cooling, which can double the print time of a plate of small parts. Objects
whose first layer differs (a raft, another first layer height) keep their own profile. With
the setting off, **Smooth** without **Adaptive** smooths only objects that have a profile.

### Print Time Estimate

After arranging, the result shows an estimated print time of the arranged plates before and
after, and their number of plate layers. The estimate cuts each object's mesh at every
layer and adds up walls and infill at the speeds in your settings (capped by the filament's
maximum volumetric speed), travel between objects, retractions, layer changes and the
minimum layer time. It leaves out acceleration, supports, bridges and the purge, so the
absolute times are lower than OrcaSlicer's; use it to compare before and after, and slice
to confirm.

To check the result, select an object and open the Variable Layer Height tool after
opening the project again.

### Plates

- **Current plate only**: only the plate selected in Prepare is arranged. Other plates, and
  their place in the object list, are not changed.
- **All plates, objects stay on their plate**: each plate is arranged with the objects
  already on it.
- **All plates, regroup by height**: all objects are sorted tallest first and fill plate 1,
  then plate 2, and so on. Objects of similar height end up on the same plate.

In every mode, objects that no longer fit move to new plates at the end.

### Save To

- **Project file**: replaces the saved project file. The previous file is kept as
  `<project>-backup.3mf` next to it (overwritten on the next run). The project must be
  saved once first.
- **New file**: writes to the path in the box, `<project>-arranged.3mf` by default.

## Command Line

The same file runs without OrcaSlicer, on a saved project:

```bash
python arrange_by_height.py project.3mf
```

```bash
python arrange_by_height.py project.3mf -o out.3mf --spacing 5 --layout rows --edge-margin 8 --plates current --plate 2 --align-y on --adaptive 0.35 --smooth 5 --each-separately --no-tops-company
```

From the command line the plugin reads the object geometry from the 3MF, which is slower for
large meshes. Inside OrcaSlicer it uses the sizes from the open model.

## Limits

- Apart from Align to Y axis (quarter turns) and Allow 180° turns, parts are not rotated:
  parts at odd angles keep their angle. Very dense plates can still need tighter Spacing and
  Edge Margin than Auto, as packed by hand.
- The prime tower is not considered. On multi-material plates, check that no object
  overlaps the prime tower, or move the tower.
- With print sequence By object, OrcaSlicer checks the gantry clearance. If more than one
  object is taller than **Height to rod**, OrcaSlicer may report a collision; move one of
  them to another row or plate.
- Plate thumbnails and sliced results in the output file are cleared. Slice again after
  opening it.

## Tests

```bash
python -m unittest discover -s tests
```
