# Settings

Each settings is a struct holding a single variable `value`. There are defined in `settings.hh` using a maccro. Usage:
```cpp

// Declare a new settings of type NewSetting that will hold a size_t
DECLARE_SETTING(NewSetting, size_t);
```

These settings are then stored into a settings container (defined in `settings_container.hh`. There are two containers:
- `RealtimeSettingsContainer`: store the real value of settings.
- `DelayedSettingsContainer`: on creation store the value of settings and keep a cache of settings that should be applied later.

Usage:
- To create a new container pass a tuple of the initial values to the constructor and all the settings as template parameters.
- To update settings in realtime, use @ref holovibes::RealtimeSettingsContainer::update_setting "update_setting".
- To update settings with a delay, use @ref holovibes::DelayedSettingsContainer::update_setting "update_setting" and apply delayed updates with @ref holovibes::DelayedSettingsContainer::apply_updates "apply_updates".
- To get the value of a setting, use @ref holovibes::SettingsContainer::get "get".
- To check if a setting is in a container, use @ref holovibes::has_setting "has_setting" or @ref holovibes::has_setting_v "has_setting_v".
Code example:

```cpp
// Create a RealtimeSettingsContainer
RealtimeSettingsContainer settings<std::string, int, float>(std::make_tuple("Hello", 42, 3.14));

// Update a setting in realtime
settings.update_setting(42);

// Get the value of a setting
int value = settings.get<int>();

// Check if a setting is in the container
has_setting_v<int, settings> // returns true
```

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
