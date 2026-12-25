# Contracts: EDITORS.Acoustic.Like.audio

## The CAD bridge, `cad.like.audio/host@1`

The CAD publishes this protocol. The repository vendors it unchanged in `vendor/cad.like.audio/contract/` and does not restate it.

| Item | Contract | Kept by |
|---|---|---|
| Protocol name | `cad.like.audio/host@1` | `js/cad/cadLink.js:68` |
| CAD address | `#/drawing?host=acoustic` | `js/main.js:94` |
| Ping of a popped-out CAD | 4 s quiet, gone after 10 s | `js/cad/cadLink.js:73` |
| Conformance test | every message validates; every sample reaches its callback | `tests/cadContract.test.mjs:10` |

## Files

| File | Format | Kept by |
|---|---|---|
| Session | `acoustic.like.audio/session@2`: overlay and the drawing name, never the geometry | `js/model/session.js:30` |
| Old files | `session@1` and bare overlay are read | `js/model/session.js:43` |
| IFC twin | IFC4X3_ADD2, millimetres, deterministic GlobalIds, `APK_` property sets | `js/ifc/roomToIfc.js:4` |
| IFC reader | ours, or an architect's IFC4 or IFC4X3 room | `js/ifc/ifcToRoom.js:660` |
| Overlay export | `<drawing>.acoustic.json`, format `acoustic.like.audio@1` | `js/ui/inspector/build.js` |
| Positions export | `<drawing>.positions.json` `{note, sources[{id,name,position}], receivers[...]}`, metres; an AcousticRooms-style shape, not validated | `js/ui/inspector/build.js:235` |

## Configuration and hosts

| Item | Contract | Kept by |
|---|---|---|
| `js/site.js` | `SITE.cad`, `SITE.picker`, `SITE.bench` | `js/site.js:13` |
| `js/site.published.js` | the published values; copied over `site.js` | `js/site.published.js:9` |
| `GET /api/bim/health`, `/api/bim/parts/<id>`, `/parts/<id>.ifc` | BIM part figures and IFC types | `js/main.js:88` |
| `GET /api/bim/bench` | the bench devices for a rack unit (ROAD-3727) | `js/site.js:19` |
| BIM picker | `apk.bim.library@1` | `js/bimLibrary.js:8` |

## Browser storage

Speakers and settings are stored per CAD file name (`js/model/store.js:160`). Viewer choices such as `acoustic.graphs` are stored too (`js/main.js:357`).

## `describe()`

The `?` panel lists inputs, outputs, controls and problem codes (`js/main.js:52`). The codes are `bad_json`, `bad_input`, `file_unreadable`, `timeout`, `permission_denied`, `storage_full` and `script_error` (`js/main.js:83`).

## Shared contracts and deployment

- `vendor/apk-contracts/` supplies the accent colour and the IFC writer (`js/brand.js:12`).
- `.apk.deploy.ini` lists the steps for `deploy_all.py`: build the CAD, test, assemble, check the frame, upload (`.apk.deploy.ini:13`).
- `.github/workflows/deploy.yml` also builds on a push to `main`, a daily timer or by hand, publishes over FTPS (port 21) with the secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` and the variable `FTP_SERVER_DIR` (`.github/workflows/deploy.yml:90`). It does not build or upload a GitHub Pages site, although its header says so. The header of `.apk.deploy.ini` says the workflow was replaced.

## Outside standards

ISO 3382-1 room parameters, ISO 9613-1 air absorption, EBU Tech 3276, ITU-R BS.775 and BS.2051, IFC (ISO 16739-1:2024).

## CAD bridge messages

| Item | Contract | Kept by |
|---|---|---|
| To the CAD | `hello`, `fit`, `mirror`, `sheet`, `palette`, `marks`, `place`, `move`, `remove`, `repaint`, `spaces`, `walls`, `layers`, `select`, `arm`, `session`, `open`, `floorplan`, `handover` | `js/cad/cadLink.js` |
| From the CAD | `ready`, `view`, `geometry`, `mirror`, `selection`, `session` | `js/cad/cadLink.js` |
| Trust | same origin only, on send and receive | `js/cad/cadLink.js` |
| Timing | `session()` waits 4 s; popped, a ping after 4 s quiet and dead after 10 s | `js/cad/cadLink.js:73` |
| Pop-out | window name `acoustic-cad`; address gets `&resume&handover=<token>` | `js/cad/cadLink.js` |
| CAD units | `in`, `mm`, `cm`, `m`, `ft` to metres | `js/cad/cadLink.js` |

## Puck messages

A `message` event `{apkos: 'puck', action: 'move', pan: {dx, dy}, zoom, orbit: {yaw, pitch}, consumers}` from the OS shell moves one view. `consumers.acoustic_room` and `consumers.acoustic_walls` set to `false` turn the frame off; a frame for the plan is passed to the CAD iframe unchanged. Frames that come from the CAD iframe are ignored (`js/ui/puck.js`).

## Session, save and IFC details

| Item | Contract | Kept by |
|---|---|---|
| `session@2` | `{format, savedAt, drawing: {fileName}, overlay}` | `js/model/session.js:30` |
| Overlay | `{format: 'acoustic.like.audio@1', fileName, settings, speakers, mics, furniture, locked}` | `js/model/store.js` |
| Save | with `APKSoftapp.saveModel`, one folder gets the `.ifc` then the session JSON, both or neither (names from `<drawing>.acoustic-session`); without it two downloads, `<drawing>.acoustic-session.json` and `<drawing>.ifc` | `js/main/sessions.js` |
| Open | `.json` session or `.ifc` text (starts `ISO-10303-21;`); floor plan `.dxf` or image | `js/model/session.js`, `js/main/sessions.js` |
| Room model | format `acoustic.like.audio/room@1`, millimetres to 0.1 mm | `js/ifc/roomModel.js:40` |
| Property sets | `APK_Space`, `APK_RoomAcoustic`, `APK_Symmetry`, `APK_AcousticResult`, `APK_AcousticMaterial`, `APK_AcousticSession`, `APK_Patch`, `APK_Surface`, `APK_Part`, `APK_SpeakerOccurrence`, `APK_MicOccurrence`, `APK_Listener`, `APK_Furniture` | `js/ifc/roomToIfc.js`, `js/ifc/props.js` |
| BIM part types | copied from `/api/bim/parts/<id>.ifc` when the type GlobalId is `part/<id>` and the predefined type is `SPEAKER`, keeping its GlobalIds | `js/ifc/partType.js:21` |
| Speaker presets dump | `node scripts/dump-speaker-presets.mjs` prints `acoustic.like.audio/speaker-presets@1` | `scripts/dump-speaker-presets.mjs` |

## Storage keys

| Key | Content |
|---|---|
| `acoustic.like.audio/v1/<drawing or untitled>` | the overlay |
| `acoustic.like.audio/licenceKey` | the last licence text typed; nothing checks it |
| `acoustic.revealSpeed`, `acoustic.graphs`, `acoustic.wizard`, `acoustic.sashes`, `acoustic.metersMinimised`, `acoustic.tour.choice` | viewer choices |
| `acx.legacy` | the Acoustic X legacy look |

## Page interfaces

| Item | Contract | Kept by |
|---|---|---|
| `?debug` | sets `window.acoustic = {store, engine}` | `js/main.js:588` |
| `window.APK_BIM_API` | overrides the `/api/bim` base | `js/acoustics/speakerLibrary.js:21` |
| Field worker | in `{id, job}`; out `{id, result}` with transferred buffers, or `{id, error}` | `js/compute/fieldWorker.js` |
| Keys | Ctrl or Cmd + S save; Ctrl+Z undo, Ctrl+Shift+Z or Ctrl+Y redo; Esc CAD mode; Delete removes the selection | `js/main/toolbar.js:212` |
| Update check | `HEAD` on the page's own files every 60 s; ETag, Last-Modified, length | `js/ui/freshness.js` |
| Downloads | meter PNG and CSV (4 decimal places); tour video `<name>-tour.mp4` or `.webm` | `js/ui/popout.js`, `js/ui/tour.js` |
| Server types | `.htaccess` sets `.mjs`, `.js`, `.json`, `.flac`, `.wav` MIME types | `.htaccess` |
| Deploy secrets | `.apk.deploy.ini` maps `FTP_*` to `ACOUSTIC_FTP_*` slots; `DEPLOY_OUT` is the build folder | `.apk.deploy.ini` |
| Commands | `npm test` (`node --test tests/*.test.mjs`), `npm run smoke:frame`; `CAD_CONTRACT_DIR` names the CAD contract to compare; `smoke-frame.mjs [folder or URL]` | `package.json`, `scripts/smoke-frame.mjs` |

## Audit coverage

Audit of 2026-12-24. This repository has about 138 script files; only the contract-bearing files below were read. All other source was searched for storage, message, network, worker, download and URL calls, not read line by line.

Read in full: `display.json`, `.htaccess`, `package.json`, `.gitignore`, `.apk.deploy.ini`, `.github/workflows/deploy.yml`, `js/site.js`, `js/site.published.js`, `js/brand.js`, `js/apkTable.js`, `js/cad/cadLink.js`, `js/model/session.js`, `js/model/store.js`, `js/main/sessions.js`, `js/ui/puck.js`, `js/ui/popout.js`, `js/ui/licence.js`, `js/ui/freshness.js`, `js/compute/fieldWorker.js`. `js/bimLibrary.js` is a byte copy of the file read in DATATYPE.KiCad.

Read in part: `js/main.js` (describe, start-up, a few later blocks), `js/ifc/partType.js`, `js/ifc/roomModel.js` and `js/ifc/roomToIfc.js` (headers and export lines), `scripts/smoke-frame.mjs`, `scripts/dump-speaker-presets.mjs`, `scripts/make-ifc-fixtures.py` (first lines), `index.html` (script, button and file input lines).

Not read: `js/acoustics/`, `js/acoustx/`, `js/audio/`, `js/compute/` (except the worker), `js/views/`, `js/ui/` (other files), `js/cad/` (`marks/`, `marks.js`, `schematic.js`), `js/main/` (other files), `js/ifc/ifcToRoom.js`, `js/ifc/placement.js`, `js/ifc/props.js` (names only), `css/`, `scripts/validate-ifc.py`, `scripts/vendor-ifc.mjs`, `tests/`, `README.md`, `vendor/`.
