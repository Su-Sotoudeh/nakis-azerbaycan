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
