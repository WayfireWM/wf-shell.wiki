# `wf-panel`

`wf-panel` provides a multifunctional panel with several available widgets (see the list of them below). The panel can place widgets on the left, in the center and on the right.

![screenshot](https://github.com/WayfireWM/wf-shell/assets/50048443/ca6c50e6-330f-4645-afc9-eeae076e4587)

## General configuration

### `css_path`

Sets custom styles.

### `widgets_left`

A space-separated list of widgets on the left side of the panel. The default value is `menu spacing4 launchers window-list`.

### `widgets_center`

Same as `widgets_left`, but in the center. The default value is `none`.

### `widget_right`

Same as `widgets_left`, but on the right side. The default value is `volume network battery clock`.

### `minimal_height`

Sets the minimal height of the panel. The default value is `24`.

### `autohide`

Enables autohide mode. If enabled, the panel automatically hides and shows when mouse cursor approaches the corresponding edge of screen. Disabled by default.

### `autohide_duration`

Sets the autohide/show duration.

### `position`

Sets the position of the panel. Currently only values `top` and `bottom` (edges) are available. The default value is `top`.

### `edge_offset`

Sets the distance between cursor and the edge of the screen that causes the panel to show if it's hidden. The default value is 20.

### `layer`

Sets the z-depth of the panel. Available values are:
 - `background`
 - `bottom`
 - `top`
 - `overlay`

Applications windows typically are on the `top` layer. The default value is `top`.

### `background_color`

Sets the panels background color. Has a special `gtk_headerbar` value which sets the background color to the headerbar color from the current theme. The default value is `gtk_headerbar`.

## Available widgets

### `battery`

### `clock`

### `command-output`

### `launchers`

### `menu`

### `notifications`

### `network`

### `spacing`

### `tray`

### `volume`

### `window-list`