# Overlays

Overlays are UI elements rendered on top of displayed images. There is also some logic and controls associated with them.
There are drawn using modern OpenGL (Vao).

## List of overlays

- Zoom: select an area with your mouse on the main display (XY view) by clicking left and then drag to select the zone (a green overlay will appear). Click right to return to default zoom.
- For the 3D cuts: press Space on the main display and move your mouse where you want, a red cross overlay will follow your mouse (the will automatically set the `X` and `Y` settings). Press Space again to fix the position. On the slice (YZ and XZ windows) a rectangular red overlay show on which frequency the calculus are made (it's the `Z` setting). You can press Space you move the rectangle and Space again to fix its position.
- Charts: When in charts recording mode you can select two zones, the signal zone and the noise one. These overlays work the same as the Zoom one
- Reticle: When clicking on display reticle a red outlined square overlay will appear.

## How to add a new overlay

| Class hierarchy | Description | Variables |
| --- | --- | --- |
| `Overlay` | Base class | `color_`: for the color of the overlay (both the fill and border color).<br/>`alpha_`: for the opacity of the border.<br/><br/> `zone_`: have a src point and a dst point (for `CircOverlay` the src point is the center).<br/>`translation_`: in OpenGL clip space [-1, 1] where (-1,-1) is the top left corner and (1,1) the bottom right one. Default at (0,0) the center.<br/>`scale_`: in the range [0,1].<br/><br/>In the end `zone_` will be converted to `translation_` and `scale_`. |

- Add a new entry in the `KindOfOverlay` enum located in the `Overlay.hh` file.
- Create a new class that inherits from:
  - `RectOverlay`: if you want an outlined rectangular overlay.
  - `FilledRectOverlay`: if you want a filled rectangular overlay with borders.
  - `SquareOverlay`: for a filled square one.
  - `CircOverlay`: for an outlined circular one.
- In the constructor specify the properties of the overlay:
  - `color_`: for the color of the overlay (both the fill and border color).
  - `alpha_`: for the opacity of the border.
  - `fill_alpha_` (only for `FilledRectOverlay` and `SquareOverlay`): the opacity of the background.
- If you want to move the overlay you can modify (in the `setBuffer` method):
  - `zone_`: have a src point and a dst point (for `CircOverlay` the src point is the center).
  - `translation_`: in OpenGL clip space [-1, 1] where (-1,-1) is the top left corner and (1,1) the bottom right one. Default at (0,0) the center.
  - `scale_`: in the range [0,1]
  - `radius_` (only for `CircOverlay`)
- In `overlay_manager.cc` create a new overload of the templated function `create_overlay`.
