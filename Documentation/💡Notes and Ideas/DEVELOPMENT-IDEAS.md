# Development ideas: EDITORS.Acoustic.Like.audio

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## The room is the CAD's, the sound is the app's
The app draws its results back into the CAD as layers (`js/cad/marks.js:15`). Geometry has one owner. Any new analysis can be a layer too.

## Three methods, side by side
Wave, energy and modal answers are computed together, each in its own range (`js/acoustics/field.js:37`). The idea is borrowed from CHORAS. No code was taken.

## A room is a building model
The IFC twin keeps materials with octave band values and stamps results with the model hash (`js/ifc/roomToIfc.js:4`). A changed room marks old results as stale. Another tool can read the same room.

## Every speaker is a part
Speakers come from the BIM library, and the saved room embeds the part's own IFC type (`js/ifc/partType.js:4`). The static site carries a copy of the parts (`js/acoustics/speakerParts.js:6`).

## Split by subject
ROAD-3752 and ROAD-3753 cut the large files into one module for each window or drawing (`js/main.js:47`). The entry file only wires them.
