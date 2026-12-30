# Connecting the PRC renderer to a PDF page

This branch stops at the renderer. The existing page still shows the PDF poster and the
3D annotation outline. The steps below describe a future port of DavidVogel100's
[viewer](https://github.com/DavidVogel100/pdfcraft/tree/cd25515a1c82f3cd64d249e09501a5579f4d88fe/crates/ui-egui/src/tools/view3d_ui)
to PdfCraft at `58b865115`. Coordinate the UI work on
[issue #1297](https://github.com/storytold/pdfcraft/issues/1297).

## What the two branches provide

- `perf/prc-render` includes David's `d228778`. The existing `model_render` automation tool
  already calls `render`. No viewer code is needed to exercise this path.
- `integration/prc-viewer-core` adds `3ce0573`. Use `render_look` with `Look` for visibility,
  highlighting and a section plane. Use `Frame::mesh_at` on the displayed frame for selection.
  Each opaque layer costs 16 bytes per pixel including the mesh ID. At 1600 × 1600 the
  256 MiB budget fits six layers (234.375 MiB). Decoded geometry, textures, cached frames
  and concurrent render requests need separate limits.

## Model identity and rendering

1. Keep the viewer state in the page session. Use the view key, document ID,
   `Document::edit_generation()`, page and `Annot3d::index` to identify a request.
   The index is the raw position in the page's `/Annots` array. The list of visible models
   can omit entries. Pass the raw index to `Document::model_3d`.
2. Reuse David's `Scene::read`, node mapping and tree controls. A valid tessellation can lack
   a tree. Keep the image usable in that case. Retain the poster and explain the limitation
   for U3D, unsupported streams and errors.
3. On native builds, decode, assemble and render off the UI thread. Bound concurrent work
   across models. Coalesce motion into one pending request per active model and replace it
   with a full-resolution request on settle. Tag replies with model identity, camera,
   output dimensions and look revision. Discard stale replies before changing the texture,
   picking frame or tree. Publish those three together. A single-threaded wasm build
   needs a separate scheduling decision before enabling interactive rendering.
4. Bound retained bytes. Evict inactive scenes and drop frames, textures and requests on
   document close or generation change. In particular, reordering or deleting a page can
   put another model at the same page and index.

## Input and display on current main

| Entry point under `crates/ui-egui/src` | Change for the port |
| --- | --- |
| `canvas/page_parts.rs` | Add a model owner and key. Round-trip page and raw index through `part_ref` and `from_part`. Use a body rank below links, annotations, fields and handles. |
| `canvas.rs` | Register a focusable part in `page_parts_of` under Select on an unobstructed page. Respect paste, form preparation and editing. Use `page_before` and `route_press` for the captured `PagePress` phases, including cancellation. |
| `canvas/page_tools.rs` | Keep unclaimed input with the active `PageTool`. Route focused keyboard commands through its claims. Preserve presenter, panel and modal handling. |
| `canvas/page_overlays.rs` | Use the same transformed box as `paint_models_3d`. Clip painting and hits to the page and viewport. Convert the pointer to pixels relative to the **full** model rectangle, even when clipped. |
| `state.rs`, `panels/side_panels.rs`, `panels/right.rs` | Register a single model tree panel with `RightPanel` and `PanelId`. Connect it to the active annotation and clear its selection when the model changes. |

The old `page_input.rs` and `page_router.rs` are gone. Avoid consuming raw egui wheel
events in the paint pass. At the pinned craft-libs revision, a canvas with a view sends
an unmodified wheel to navigation before the page body runs. A tool can claim a modified
wheel through `ToolClaims::modified_wheel` and `CanvasTool::wheel`. Scope claims to
the active model under the pointer. To support plain wheel zoom inside the model, arrange
arbitration in the shared wheel service before view navigation. Test for page jumps in
single-page mode and double zoom in continuous mode.

Give the model a translated accessible name, focus and a visible focus indication. Offer
turn, pan, zoom, reset, tree navigation and section controls by keyboard. Escape must release
model interaction and return focus. Announce loading failures and selection changes.

## Camera and picking

Use the saved view conversion in `crates/automation/src/model_render.rs` as the reference
for projection, background and aspect ratio. Keep the original camera for reset.
`Orbit::looking` takes direction and up but cannot encode an arbitrary saved lens on its
own. Check the first motion for a framing jump. For fitted views use `nav::Orbit`,
`nav::reach`, `turn` in radians, `pan_by` in model radii and `zoom_at` with pointer
offsets in picture heights, positive right and up.

David's [sixth commit](https://github.com/DavidVogel100/pdfcraft/commit/ae1d23beb5ad06ca7db304c672baeebab5e2f3c8)
adds `Frame::point_at`. Carry that part with the viewer if orbiting around a clicked
surface. It requires the retained depth buffer. Pass the exact camera that drew the frame
and feed the recovered opaque point to `Orbit::anchor_at`. A translucent mesh can be
selectable where there is no opaque pivot. In that case keep the previous orbit centre.

A local headless check combined the scene reader with the compressed triangle from
`crates/automation/tests/it/model_render.rs`. Turning, panning, zooming, picking, hiding,
highlighting, cutting and resetting worked. A separate check with the depth lookup from
the sixth commit kept an off-centre opaque point under the same pixel after turning
in orthographic and perspective views. Neither check exercises page events or a window.

## Checks for the UI port

- Cover overlapped links and fields, drag capture outside the page, cancellation,
  crop and rotation, high DPI and a click while a replacement frame is pending.
- Move and delete pages, undo, replace a document and close a tab during rendering.
  Force a late reply and verify it cannot overwrite another model.
- Scroll through many large models and measure resident memory, queued requests and
  UI response. Check that the last image settles at full resolution.
- Verify saved cameras, two models on one page, a shared stream, no tree, malformed
  input and a U3D poster. Test keyboard-only use and inspect the accessibility tree.
- Keep measurement, annotation writes, exploded views and CAD export outside this port.
