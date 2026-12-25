# Operator manual: ACOUSTICS.LIKE.AUDIO

## Purpose

The page designs the acoustics of a room. You draw the room in the CAD that the page shows. The page adds speakers, microphones, furniture and finishes. It paints the sound field on the plan, the elevations and a 3-D view. It reads the results on a meter bridge and gives advice.

![The 3-D view of a room with a 7.1.4 speaker system](../📸Shots/acoustic-3d.png)

Figure 1. The 3-D cut-away of a room with a 7.1.4 layout.

![The wizard page with room shapes](../📸Shots/acoustic-wizard.png)

Figure 2. The first step of the wizard: the room shape.

## Before you start

- You need a current browser.
- You must build the CAD editor and serve it beside this folder. The address is in `js/site.js`.
- For BIM parts you need the BIM library. Without it, the page uses the part figures that it carries.

## Start

1. Open the tile **Acoustic Like Audio** in APK.audio.
2. Or open `index.html` from a web server that also serves the CAD editor.
3. Press **🧭 Wizard**. It guides you through a first room.

## Draw the room

1. Press **✋ CAD** and draw the room as a closed loop.
2. Or press **🎲 Room** to pick a shape from the library.
3. Press **▭ Walls** to move, join and set the walls.
4. To load a plan, press **📂 Open**, then **Open floor plan**. A `.dxf` becomes the drawing. You trace over an image.
5. Press **Esc** to edit in the CAD again.

The page asks for a licence key before it opens a file. It does not check the key. Press **Enter**.

## Place speakers and microphones

1. Press **🔊 ＋ Speaker**, then click the plan.
2. Press **🎤 ＋ Mic**, then click the plan.
3. Hold **Shift** to place more than one.
4. Drag a device in an elevation to set its height.
5. Pick a speaker arrangement and press **Place** to put a set around the mix seat.

## Look at the result

1. Press **▦ 6 views**, **◫ 3-D** or **🧱 Wall**.
2. Select **Wave**, **Energy** or **Modal** as the method.
3. Press **▶ Sweep** to move the frequency.
4. Press **✳ Ray tracing** to draw the reflections.
5. Read the meter bridge for the selected microphone.
6. Open the **Advisor** tab and read the warnings.

## Add treatments and racks

1. Use the **Materials** tab to pick a finish or a product.
2. Draw the patch on an elevation or on the ceiling in the CAD.
3. To fill a rack, select it and press **📚 Library** (Ctrl+Shift+L).

## Save and open

1. Press **💾 Save** (Ctrl+S).
2. Keep both files together: `<drawing>.acoustic-session.json` and `<drawing>.ifc`.
3. Save the drawing in the CAD. The session file holds no drawing.
4. To open, press **📂 Open**, then **Open project**, and select the `.json` or the `.ifc` file.

CAUTION: The page also keeps your work in the browser, under the CAD file name. A cleared browser loses it.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The plan says `No CAD`. | The popped-out CAD window does not answer. | Press **⇲ Dock** or reopen the window. |
| The plan tile is empty. | The CAD build is missing at the address in `js/site.js`. | Build the CAD editor and serve both folders. |
| A banner says that the app was updated. | The server has newer files. | Press **⟳ Refresh**. The room stays. |
| A warning names an unknown palette id. | A drawn patch has no material. | Paint the patch again. |
| A rack item is flagged. | It overlaps, runs off the top, or is too deep. | Move or change the item. |

## Limits

- The results are estimates. The page does not certify a room.
- The modal method uses the box of the working space.
- The image sources use the mean floor and ceiling height of a sloped room.
- The advice about layouts uses ITU-R BS.2051 angles. Atmos certification is the Dolby tool's job.
