# Print a picture as big filament dots

*How-to guide · Dot Art 1.0.0 · OrcaSlicer 2.5*

Dot Art turns a picture into a halftone: blobs of a second filament on a printed base, where the blob size carries the tone. This guide takes you from installing the plugin to your first print on a Bambu Lab X1 Carbon with an AMS.

**Contents:** [1. Install](#1-install-subscribe-and-activate) · [2. Find the tab](#2-where-the-tab-is) · [3. First print](#3-your-first-print-step-by-step) · [4. Key settings](#4-the-key-settings) · [5. Printing tips](#5-printing-tips-x1-carbon-ams-cool-plate-supertack) · [6. Troubleshooting](#6-troubleshooting)

## 1. Install, subscribe and activate

Dot Art runs inside OrcaSlicer 2.5 and needs nothing else installed.

1. Open OrcaSlicer and go to the home page (the house icon at the left of the tab bar).
2. Open **OrcaCloud** and sign in to your Orca Cloud account.
3. Search for **Dot Art**, open its page and press **Subscribe**. OrcaSlicer downloads the plugins your account subscribes to.
4. Open the **Plugins** dialog, find Dot Art and switch it on. Dot Art asks for no extra permissions.
5. If the tab does not show up right away, restart OrcaSlicer.

> [!NOTE]
> Dot Art adds two things: the **Dot Art** tab, where you design the picture, and a slicing step called **Dot Art G-code**, which places the blobs when you slice. You'll use both.

## 2. Where the tab is

Once the plugin is active, **Dot Art** appears in the main tab bar, after Prepare, Preview, Device, Project and Calibration.

![OrcaSlicer's tab bar with the Dot Art tab selected after Calibration](tab-strip.png)

*The Dot Art tab in OrcaSlicer 2.5.2.*

The tab has four columns. From left to right: settings, the picture, a preview of the planned blobs, and a checklist with the save button.

![The empty Dot Art tab: settings on the left, an empty picture box, an empty preview and the Before you slice checklist](tab-empty.png)

*The tab before a picture is chosen. The checklist on the right reads your printer and filament settings.*

## 3. Your first print, step by step

### Step 1: Set up the printer and two filaments

On the **Prepare** tab, choose the Bambu Lab X1 Carbon with the **0.4 mm** nozzle. Add a second filament, so you have one for the base and one for the dots. A light base with dark dots gives the strongest picture, for example white and black PLA.

### Step 2: Choose a picture

Open the **Dot Art** tab and press **Choose a picture**. Drag the picture to move it inside the frame, and scroll to zoom. Pick a picture with a clear subject and strong light and shadow. Fine detail is lost at this dot size.

![The Dot Art tab with a shaded ball picture loaded and its halftone preview of black dots on white](tab-picture.png)

*The plugin's sample picture, a shaded ball, at the default 100 mm with 3 mm blobs at 3.2 mm spacing. The preview uses your filament colors. Below it the tab estimates the dot count, the dot layer's time and the filament it uses.*

### Step 3: Choose the shape and size

Under **Size**, pick a frame shape: square, circle, rectangle, oval, rounded rectangle or hexagon. The base is made in the same shape, and only blobs inside the frame are kept. Then set the art size. **Base margin** adds a plain border around the art, and **Base layers** sets how thick the base is.

![The Dot Art tab with the Circle shape selected; the preview shows the dots inside a round frame](shape-circle.png)

*The same picture with the Circle shape. The size field changes to Art diameter.*

### Step 4: Check the list

The **Before you slice** list on the right shows what is still missing. All of its points should be green before you slice. The last one, **Select the slicing step**, is done in Step 6.

### Step 5: Save the job and add the base

Press **Save job and add base to plate**. Dot Art saves your settings and the picture, and puts a flat base on the plate with each filament already assigned. You'll find it on the **Prepare** tab.

![The Prepare tab with the Dot Art base, a 106 by 106 by 1.2 mm plate, in the middle of the bed](base-on-plate.png)

*The base on the plate: 106 × 106 × 1.2 mm for a 100 mm picture with a 3 mm margin. It is plain until you slice.*

> [!WARNING]
> If you change any setting in the tab later, press the save button again before slicing. The slice uses the last saved job.

### Step 6: Turn on the prime tower and the slicing step

1. In the process settings, open **Multimaterial** and turn on **Prime tower**. Without it, the first blobs print in the previous filament's color.
2. In the process settings, open **Others** and find **Slicing Pipeline Plugin**. It is an advanced setting, so switch the settings view to Advanced if you don't see it. Press **Add plugin** and choose **Dot Art G-code**.
3. Save the process preset, so the setting stays. Prints that are not a Dot Art base are left unchanged, so you can leave it on.

### Step 7: Slice and check the preview

Press **Slice plate**. While slicing, the Dot Art step finds the base's top layer and replaces it with blobs. The preview then shows the blobs on the base. Each blob is drawn as a small diamond there, but it prints as a round dome.

Back on the Dot Art tab, press **Check last slice** to see what the step did, with the blob layer's time and filament. OrcaSlicer's own totals still count the plain top layer, so use the tab's numbers for the dots.

### Step 8: Print

Send the plate to the printer from OrcaSlicer with **Print plate**, as with any other print.

## 4. The key settings

<img src="settings-more.png" alt="The Blobs, Nozzle and Tone sections of the Dot Art tab, opened" width="370">

*Blobs, plus the Nozzle and Tone sections opened.*

### Blobs

| Setting | What it does |
| --- | --- |
| Spacing | Distance between blob centers. Smaller spacing means more dots and more detail. Below the largest blob's width, the darkest blobs merge. The tab gives the lowest value it allows. |
| Smallest blob | The size of the palest dots. |
| Largest blob | The size of the darkest dots, up to 8 mm. |
| Skip tones below | Tones lighter than this get no dot at all, so highlights stay clean. |
| Dark tone extra | Extra filament in dark areas, for a deeper black. |

### Nozzle

**Lowest height over base** and **Dome height** set where the nozzle holds over each blob. **Blob flow** is how fast filament comes out, and **Hold after blob** is a short pause before the nozzle moves on. **Retraction** and **Z lift** act after every blob. Retraction starts from your printer preset.

### Tone

**Auto tone** stretches and sharpens the picture first, and is on by default. **Invert** makes a negative. **Contrast** and **Gamma** reshape the tones: gamma below 1 lightens the picture, above 1 darkens it.

> [!NOTE]
> The defaults are 3 mm blobs at 3.2 mm spacing, which have been printed. Spacing below about 3 mm has not been print-tested yet, so try it on a small picture first.

## 5. Printing tips: X1 Carbon, AMS, Cool Plate SuperTack

- **Filaments in the AMS.** Load the base filament and the dot filament in two AMS slots, and match them to the Base and Dots choices at the top of the tab.
- **Plate.** Choose **Bambu Cool Plate (SuperTack)** as the plate type in OrcaSlicer so it matches the plate on the printer.
- **Prime tower on.** The tower purges the base color before the first blobs. With it off, the smallest dots can come out pale or in the base color.
- **Start small.** A first test of about 60 mm shows your blob sizes and strings quickly. The tab's time estimate updates as you change the size.
- **Send from OrcaSlicer.** Slice and send with Print plate, so the blobs made by the slicing step go to the printer.

### Strings between dots

Thin strings between the blobs usually mean the filament's retraction or temperature needs adjusting. Each blob ends with a retraction and a lift, so this is where to start:

1. Raise **Retraction** in the tab's Nozzle section a little at a time, for example in 0.2 mm steps.
2. Try a slightly lower nozzle temperature in the filament preset.
3. Make sure the dot filament is dry. Damp filament strings more.

Remove any remaining strings after printing, once the print has cooled.

## 6. Troubleshooting

**The top of the base prints solid, with no dots.**
The slicing step did not run. Check that **Slicing Pipeline Plugin** includes **Dot Art G-code** in the process preset you are using, then slice again. After updating the plugin, open the tab and save the job again.

**The first dots are pale or the wrong color.**
Turn on the prime tower in the process settings, under Multimaterial.

**The tab says to add a second filament.**
Dot Art needs two filaments in the project. Add one in the filament list on the Prepare tab and choose it as Dots.

**The checklist asks for a 0.4 mm nozzle.**
The blob sizes and flows are tuned for a 0.4 mm nozzle. Choose the 0.4 mm printer preset.

**The base on the plate has the old size.**
Delete the base from the plate and press **Save job and add base to plate** again.

**OrcaSlicer's time and weight look too low.**
They count the plain top layer. The Dot Art tab shows the blob layer's real time and filament.

**The preview shows diamonds, not round dots.**
That is how the preview draws a blob. It prints as a round dome.

**The Dot Art tab is missing.**
Check that Dot Art is switched on in the Plugins dialog, then restart OrcaSlicer.

---

Dot Art 1.0.0 for OrcaSlicer 2.5. Screenshots taken in OrcaSlicer 2.5.2 with the plugin's own sample picture.
