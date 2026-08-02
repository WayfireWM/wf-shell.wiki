# wf-dock

`wf-dock` provides a simple dock. It displays an icon for each open window. Clicking an icon minimizes/unminimizes the corresponding window.


![view_2023-08-04_04-34-58](https://github.com/WayfireWM/wf-shell/assets/50048443/b0a1ace5-04c7-41b4-ad93-d76cb4ed2473)

## Configuration options

### `css_path`

Path to a custom styles sheet file.

### `autohide`

`true` or `false`. Enables autohide mode for dock. Approaching the mouse cursor to the corresponding screen edge will cause the dock to show. Enabled by default.

### `autohide_duration`

Sets the dock's autohide/show animation duration. The default value is `300`.

### `autohide_show_delay`

Amount of time the cursor needs to be in the hotspot before showing. Defaults to `300`

### `autohide_hide_delay`

Amount of time the cursor needs to be out of the hotspot before hiding. Defaults to `500`

### `position`

Sets which edge the dock is attached to between `top`, `left`, `right` and `bottom`. The default value is `bottom`.

### `max_per_line`

If the value is greater than 0, the dock will have a maximum amount of entries per line, and reflow in a new line for new entries.

### `full_span`

Wether the dock should extend all the way to the left and right edges of the screen; or top and bottom depending on it’s position. Defaults to `false`.

### `minimal_height`

Sets the minimal height of the dock. The default value is `100`.

### `minimal_width`

Sets the minimal width of the dock. The default value is `100`.

### `icon_height`

Sets the height of icons. The default value is `72`.

### `edge_margin`

Sets some empty space between the dock and the edge it is attached to. Defaults to `0`.

### `mirror_margin`

If autohide is disabled, apply the margin both to the screen edge and the windows. Defaults to `true`.

### `edge_hotspot_size`

Sets the distance between cursor and the edge of the screen that causes the dock to show if it's hidden. The default value is `20`.

### `adjacent_edge_hotspot_size`

Hotspots for showing a hidden dock are placed on the edges of outputs that are adjacent to the edge of the window it is placed on. Controls their size. Defaults to `20`.

### `show_close`

Keep all window icons for up to 2 seconds to allow CSS animations. Defaults to `true`.