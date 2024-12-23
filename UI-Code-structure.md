# Introduction

The UI is created with Qt. Layouts are saved in `.ui` files located at `./Holovibes/assets/ui/`. They are four `.ui` files:
- `mainwindow.ui`: global behavior are implemented in `MainWindow.cc/hh` and panel specific features are implemented in separate files. (Ex: view panel logics are implemented in `view_panel.cc/hh`).
- `lightui.ui`: more user friendly UI implemented in `Lightui.cc/hh`.
- `advancedsettingswindow.ui`: Not all settings are in the Mainindow some are only accessible in this window. Implemented in `AdvancedSettingsWindow.cc/hh`
- `plotwindow.ui`: chart plotting. Implemented in `PlotWindow.cc/hh`.

Styles are done with CSS. The main stylesheet is located at `./Holovibes/assets/style/`.

# Logic

The UI calls API functions to trigger specific actions or request a value. Most of API functions have a `ApiCode` as return value. Depending on this value, the UI will be refreshed.