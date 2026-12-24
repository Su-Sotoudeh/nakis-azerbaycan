# WebGL Fitting Room — Architecture Plan

## Product decision
The new fitting room is a browser-based, real-time 3D experience (WebGL), with a realistic human presentation. It must preserve the existing store, product catalogue, and primary cart implementation.

## Current integration points
- `tryon.html` loads `data.js`, `app.js`, then `tryon-pro.js`.
- `app.js` owns the primary cart and exposes `window.NaghshCart.addCustom(item)`.
- `app.js` calls `window.initTryonPro()` after rendering the try-on page, including after a language change.
- The current `tryon-pro.js` is a 2D SVG mannequin. It is the replacement boundary; the cart API remains unchanged.

## Proposed runtime
- Three.js + WebGL for the interactive scene, camera orbit, zoom, lighting and garment rendering.
- GLB/glTF assets for the human base, rig and garment.
- A rigged human model with authored body-shape morph targets (or equivalent parametric mesh controls) for height, shoulder width, chest, waist, hip and limb proportions.
- A separate white T-shirt garment mesh with UVs and physically based materials.
- Garment fit controls drive garment morphs/pattern parameters; fabric drape simulation is a later enhancement, not implied by simple scaling.
- Embroidery remains a texture/decal layer attached to the garment surface.
- Pose controls select authored idle/standing poses; later versions may add walk/turn animations.
- All user selections are serialized into the existing `NaghshCart.addCustom(...)` call.

## Important asset requirement
A photorealistic and correctly deforming try-on cannot be achieved by drawing a more elaborate SVG or by loading an arbitrary static GLB. The human and T-shirt assets must be authored or licensed with:
1. A rig suitable for the intended poses.
2. Named mesh/material parts for garment replacement.
3. Body morph targets (or a parametric base mesh) for body measurements.
4. Garment morph targets / garment pattern parameters that respond to the body.
5. Commercial-use rights documented in the repository.

A static GLB can provide a useful first 3D viewer, but it cannot honestly deliver shoulder/body morphing or physically correct shirt fit. Do not ship a static model as if it supports these functions.

## Delivery stages
1. **Asset validation:** select male/female base meshes and a white T-shirt asset; inspect mesh separation, rig, morph targets, texture sizes, mobile performance and license.
2. **3D viewer vertical slice:** load one approved GLB in Three.js; add orbit, zoom, responsive canvas, lighting and graceful fallback.
3. **Body controls:** connect height, shoulder, chest, waist, hip and pose controls to actual model deformation.
4. **Garment system:** fit a separate white T-shirt to the body, expose standard sizes and numeric garment measurements, and update live.
5. **Embroidery + cart:** position/scale design on the garment surface and send full specifications to the existing cart API.
6. **QA:** mobile and desktop testing, keyboard/accessibility, performance, language switching, and regression tests for the existing cart.

## Acceptance criteria
- User can rotate the model through 360 degrees and zoom on desktop and touch devices.
- Changing a body measurement visibly changes the 3D body mesh, not only the controls or a 2D image.
- The T-shirt follows the changed body shape and updates without a page reload.
- Default T-shirt colour is white.
- Standard size and centimetre-based numeric controls are both available.
- Pose changes are selectable and stable.
- Embroidery stays attached to the garment as the model rotates.
- Adding a design uses `window.NaghshCart.addCustom`; no parallel or replacement cart is introduced.
- The existing store pages and cart continue to work unchanged.

## Current status
Architecture branch created. The current repository contains the 2D SVG-based fitting-room module and no validated photorealistic, morph-enabled human/T-shirt asset pair yet. The next implementation step is asset validation before replacing the current production fitting room.


## Implementation update — WebGL prototype
- Added `tryon-webgl.js`, loaded as an ES module from `tryon.html`, using Three.js 0.180.0.
- Added a real WebGL scene with lighting, perspective camera, pointer orbit, zoom, front/side/back views, and responsive resizing.
- Added parametric 3D body geometry that rebuilds when height, shoulder width, chest, waist, or hip measurements change.
- Added a separate 3D T-shirt shell with live colour, fit, width, length, and sleeve controls; added embroidery texture placement and custom image upload.
- Custom order submission calls the existing `window.NaghshCart.addCustom(...)` API. The existing cart implementation was not replaced.
- Added a guard in `app.js` so a language change does not overwrite the active WebGL room with the retired 2D preview.
- The current body/garment are parametric prototype meshes, not a photorealistic scan, production clothing pattern, rigged GLB, or cloth-physics simulation. This is intentionally labelled as an approximate preview.

## Asset research
A promising next production asset pipeline is Ara 3D Gen (`gustavtk/3d-gen-TU`). Its repository describes a MakeHuman-based human system with 900+ morph targets, rigging, animations, garment proxies, GLB export, and CC0 character data; its source code is MIT-licensed. The README says asset setup downloads about 420 MB and builds about 85 MB of public assets, so it should be integrated as a deliberate asset/build pipeline rather than copied casually into this static store. Before shipping generated characters, retain the upstream MIT notice and verify the exact asset bundle and garment rights. See https://github.com/gustavtk/3d-gen-TU and https://github.com/gustavtk/3d-gen-TU/blob/main/LICENSE.

## Remaining before production release
1. Replace the interim parametric human with a validated Ara/MakeHuman-derived GLB or an equivalent approved realistic model, and confirm body morphs work in the browser.
2. Fit and validate a separate T-shirt garment against the body morphs; current shell deformation is a visual approximation, not a sewing pattern.
3. Add calibrated embroidery surface attachment/UV mapping, more robust pose handling, and mobile performance checks.
4. Run browser QA on GitHub Pages, including WebGL support/fallback, language switching, mobile touch controls, and cart regression.
5. Only then merge this branch into `main`.
