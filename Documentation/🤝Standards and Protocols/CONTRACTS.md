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
| Overlay and positions export | `.acoustic.json`; an AcousticRooms-style shape, not validated | `js/ui/inspector/build.js:235` |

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
- `.github/workflows/deploy.yml` also builds and uploads over FTPS (`.github/workflows/deploy.yml:75`).

## Outside standards

ISO 3382-1 room parameters, ISO 9613-1 air absorption, EBU Tech 3276, ITU-R BS.775 and BS.2051, IFC (ISO 16739-1:2024).
