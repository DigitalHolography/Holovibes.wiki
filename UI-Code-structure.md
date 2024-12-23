# Introduction

The UI is created with Qt. Layouts are saved in `.ui` files located at `./Holovibes/assets/ui/`. They are four `.ui` files:
- `mainwindow.ui`: global behavior are implemented in `MainWindow.cc/hh` and panel specific features are implemented in separate files. (Ex: view panel logics are implemented in `view_panel.cc/hh`).
- `lightui.ui`: more user friendly UI implemented in `Lightui.cc/hh`.
- `advancedsettingswindow.ui`: Not all settings are in the Mainindow some are only accessible in this window. Implemented in `AdvancedSettingsWindow.cc/hh`
- `plotwindow.ui`: chart plotting. Implemented in `PlotWindow.cc/hh`.

Styles are done with CSS. The main stylesheet is located at `./Holovibes/assets/style/`.

# Logic

The UI calls API functions to trigger specific actions or request a value. Most of API functions have a `ApiCode` as return value. Depending on this value, the UI will be refreshed.

# Adding Elements to Front with QtCreator

- In **QtCreator**, load a `.ui` file
- Add a widget and change its name in the right column.
- Open as plain text the `.ui` file and add in the `<slots>` element at the end of the file a slot with the prototype of the function (ex: `<slot>functionName(args)</slot>`).
- Add a new slot in _QtCreator_ cliking on the green '+' on the middle.
- Fill the 4 columns with the name of your function in the last column.
- Add the prototype in the `{Panel}.hh` and implement it in `{Panel}.cc`.

If you want to use a custom widget, you can change its class in the `.ui` file directly if it doesn't work in **QtCreator**.

# Overlays

> [!NOTE]
> Overlays are UI elements rendered on top of displayed images. There is also some logic and controls associated with them.
>
> There are drawn using modern OpenGL (Vao).

## List of overlays

- Zoom: select an area with your mouse on the main display (XY view) by clicking left and then drag to select the zone (a green overlay will appear). Click right to return to default zoom.
- For the 3D cuts: press Space on the main display and move your mouse where you want, a red cross overlay will follow your mouse (the will automatically set the `X` and `Y` settings). Press Space again to fix the position. On the slice (YZ and XZ windows) a rectangular red overlay show on which frequency the calculus are made (it's the `Z` setting). You can press Space you move the rectangle and Space again to fix its position.
- Charts: When in charts recording mode you can select two zones, the signal zone and the noise one. These overlays work the same as the Zoom one
- Reticle: When clicking on display reticle a red outlined square overlay will appear.

## How to add a new overlay

| Class hierarchy | Description | Variables |
| --- | --- | --- |
| `Overlay` | Base class | `color_`: the fill and border color.<br/>`alpha_`: the opacity of the border.<br/><br/> `zone_`: have a src point and a dst point.<br/>`translation_`: in OpenGL clip space [-1, 1] where (-1,-1) is the top left corner and (1,1) the bottom right one. Default at (0,0) the center.<br/>`scale_`: in the range [0,1].<br/><br/>In the end `zone_` will be converted to `translation_` and `scale_`. |
| `RectOverlay` -> `Overlay` | an outlined rectangular overlay. | |
| `FilledRectOverlay` -> `RectOverlay` | a filled rectangular overlay with borders. | `fill_alpha_`: the opacity of the background.|
| `SquareOverlay` ->  `FilledRectOverlay` | a filled square overlay | |
| `CircOverlay` -> `Overlay` | an outlined circular overlay | `resolution_`: the number of line segments generated to approximate the circle shape.<br/>`radius_`: the radius of the circle.<br/>`zone_.src()`: the center of the circle|

- Add a new entry in the `KindOfOverlay` enum located in the `Overlay.hh` file.
- Create a new class that inherits from one of the class above.
- In the constructor specify the properties of the overlay (`color_`, `alpha_`, ...).
- If you want to move the overlay change the value of whether `zone_` or `translation_`/`scale_` in the `setBuffer` method.
- In `overlay_manager.cc` create a new overload of the templated function `create_overlay`.

## Use overlay

```cpp
// Display the overlay `OverlayKind`
UserInterfaceDescriptor::instance().mainDisplay->getOverlayManager().create_overlay<gui::OverlayKind>();

// Hide the overlay `OverlayKind`
UserInterfaceDescriptor::instance().mainDisplay->getOverlayManager().disable_all(gui::OverlayKind);
```
