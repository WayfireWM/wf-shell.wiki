# `wf-panel`

`wf-panel` provides a multifunctional panel with several available widgets (see the list of them below). The panel can place widgets on the left, in the center and on the right.

![screenshot](https://github.com/WayfireWM/wf-shell/assets/50048443/ca6c50e6-330f-4645-afc9-eeae076e4587)

On the screenshot:
```ini
widgets_left = menu window-list
widgets_center = launchers
widgets_right = notifications tray volume battery clock
```

## General configuration

### `css_path`

Sets custom styles.

### `widgets_left`

A space-separated list of widgets on the left side of the panel. The default value is `menu spacing4 launchers window-list`.

### `widgets_center`

Same as `widgets_left`, but in the center. The default value is `none`.

### `widget_right`

Same as `widgets_left`, but on the right side. The default value is `volume network battery clock`.

### `full_span`

Wether the panel should extend all the way to the left and right edges of the screen; or top and bottom depending on it’s position. Defaults to `true`.

### `center`

Ensure the panel’s contents are always centered on the `widgets_center`. Defaults to `false`. 

### `minimal_height`

Sets the minimal height of the panel. The default value is `24`.

### `minimal_width`

Sets the minimal width of the panel. The default value is `24`.

### `autohide`

Enables autohide mode. If enabled, the panel automatically hides and shows when mouse cursor approaches the corresponding edge of screen. Disabled by default.

### `autohide_duration`

Sets the duration of the animation to autohide/show the panel, in miliseconds. Defaults to `300`.

### `autohide_show_delay`

Amount of time the cursor needs to be in the hotspot before showing. Defaults to `300`

### `autohide_hide_delay`

Amount of time the cursor needs to be out of the hotspot before hiding. Defaults to `500`

### `outputs`

Outputs on which to show a panel instance. A comma separated list of output names on which to show panel instances. Set to * wildcard for all outputs, which is the default.

### `position`

Sets which edge the panel is attached to between `top`, `left`, `right` and `bottom`. The default value is `top`. Most widgets adopt a vertical-friendly layout when the panel is put on the left or right.

### `edge_margin`

Sets some empty space between the panel and the edge it is attached to. Defaults to `0`.

### `mirror_margin`

If autohide is disabled, apply the margin both to the screen edge and the windows. Defaults to `true`.

### `edge_hotspot_size`

Sets the distance between cursor and the edge of the screen that causes the panel to show if it's hidden. The default value is 20.

### `adjacent_edge_hotspot_size`

Hotspots for showing a hidden panel are placed on the edges of outputs that are adjacent to the edge of the window it is placed on. Controls their size. Defaults to `20`.

### `layer`

Sets the z-depth of the panel. Available values are:
 - `background`
 - `bottom`
 - `top`
 - `overlay`

Applications windows typically are on the `top` layer. The default value is `top`.

### `force_show_popup`

When the panel has a popup, show it over other windows, even if it and the panel would be hidden otherwise. Defaults to `true`.

### `menus_change_motion`

When a widget has a popup open, hovering over other widgets that have one will cause them to pop out and hide the previous one. Defaults to `false`.

### `background_color`

Sets the panel's background color   
Examples:   
background_color = rgba(10, 50, 100, 0.7) #cool blue; 70% opacity (30% transparent)   
background_color = \\#00FF0066  #bright green; 40% opacity (60% transparent)   
background_color = rgba(0, 0, 0, 0.6)  # black; 60% opacity   

## Available widgets

### `battery`

Shows battery information.

#### `battery_status`

Specify what information is displayed. Possible values:
 - `icon` — only icon
 - `percentage` — icon and battery percentage
 - `full` — icon, percentage and remaining (dis)charging time 
 - `percentage_overlay` — similar to `percentage`, but the number is overlaid on the icon

#### `battery_icon_size`

Sets the icon size. The default value is `0`, following the panel’s.

#### `battery_icon_invert`

Inverts the battery icon colors if enabled. Enabled by default.

#### `battery_font`

Sets the font for battery information label. `default` value means that the font from the current GTK theme is used. The default value is `default`.

### `brightness`

Controls the brightness level of screens. Supports integrated screens of devices and (most) external monitors plugged in with HDMI/DP/USB-C if wf-shell was compiled with ddcutil.

Shows a popover when clicked with a slider for each available screen.

The widget tries to match the screen with the output the panel is on to isolate it’s slider, show it’s current brightness with the icon, and change it’s brightness when scrolling on the widget. 

#### Troubleshooting

If a screen doesn’t appear in the widget, it is likely to be one of the following problems :
- for integrated screens, your hardware simply isn’t supported by the operating system. Check if the device exists in sysfs (`ls /sys/class/backlight`)
- for integrated screens (devices exposed in sysfs), your user may lacks the permissions necessary to change the brightness (writing to `/sys/class/backlight/<device>/brightness`). In this case, check the permissions and groups of your user, on non-systemd/non-elogind systems, you probably need to add yourself to the `video` group, or may need to register your own udev rule.
- similarly, for external monitors, your user needs to be able to write to i2c devices. Systemd/elogind systems should have this working out of the box, as well as the following udev rule : `KERNEL=="i2c-[0-9]*", SUBSYSTEM=="i2c-dev", GROUP="video", MODE="0660"`
- for external monitors, it is known some USB hubs mess with MCCS support. If your setup uses hubs or adapters, try without them.
- for external monitors, they simply may not support MCCS, although it is supported by most recent monitors with the previously mentioned connectivity.
- similarly, `[ddcutil](https://github.com/rockowitz/ddcutil)` itself might have some problems with it. Run `ddcutil detect` and check the output to know if your monitor is supported. If yes, please open an issue on wf-shell. If not, this is likely an issue with ddcutil.

#### `brightness_popup_on_change`

When a monitor’s brightness changes, it’s widget pops out it’s slider. Set to this `false` to disable this behavior. Defaults to `true`.

#### `brightness_popup_timeout`

Number of seconds that the popup will appear for. Defaults to `2.5`.

#### `brightness_slider_length`

Change the length of the brightness sliders. Defaults to `300`.

#### `brightness_scroll_sensitivity`

Multiplier to the brightness change when scrolling. Default is `1`.

#### `brightness_invert_scroll`

Inverts which direction to scroll to lower/raise the brightness. Defaults to `false`.

#### `brightness_spacing`

Internal spacing of the popover. Defaults to `8`.

#### `brightness_icon_size`

The size of the icon. The default value is `0`, following the panel’s.

### `clock`

Displays the current datetime. Shows a popup with a simple calendar widget on click.

#### `clock_format`

Clock format to be displayed. See the full list of available format modifiers [here](https://lazka.github.io/pgi-docs/#GLib-2.0/classes/DateTime.html#GLib.DateTime.format). The default value is `%e %A %H:%M`.

#### `clock_font`

Sets the font for the clock's label. `default` value means that default font from the current GTK theme is used. The default value is `default`.

### `command-output`

Displays several items, each containing an icon and a label. The text of the label is set from the output of a command which is launched as a subprocess periodically to update the text. Inspired by [this plugin](https://docs.xfce.org/panel-plugins/xfce4-genmon-plugin/start) for XFCE panel.

#### `command_output_max_chars`

Max characters of the command output to display on the panel. The default value is `10`.

#### `commands`

Each item has a name and can be configured independently. To add a new item, add `command_output_<name>` option in the panel's config section. The following options are available for each item:

##### `command_output_<name>`

The command which output is used to update the label. To configure the look of the output, use [Pango Markup](https://docs.gtk.org/Pango/pango_markup.html). This option is required to be specified.

##### `command_output_tooltip_<name>`

The command which output is used to update the item's tooltip. Supports [Pango Markup](https://docs.gtk.org/Pango/pango_markup.html) as well. Leave empty or not specified to disable tooltip. 

##### `command_output_period_<name>`

Time in seconds, sets how often the command is launched to get a new output and update the label. Set `0` to only update on startup. Set `-1` to only update by clicking the item and to leave the label empty on startup. The default value is `0`.

##### `command_output_icon_<name>`

The icon name to be shown. Leave empty to hide the icon. The default value is `text-x-script`.
Optionally, using the full file path, instead of just the icon name, will allow the icon to be updated at each interval set in command_output_period_<name>. This is useful if you want the icon to update when the command output changes. 

##### `command_output_icon_size_<name>`

Sets the icon size. The default value is `0`, following the panel’s.

##### `command_output_icon_position_<name>`

The position of the icon relatively to the label. Available values are `top`, `bottom`, `left` and `right`. The default value is `left`. 

### `launchers`

Displays several application launchers. Hovering a launcher icon causes the icon to scale.

#### `launchers_spacing`

Sets spacing between launcher's icons. The default value is `4`.

#### `launchers_size`

Sets size of the icons. The default value is `42`.

#### `launchers_animation_duration`

Duration of scaling animation. The default value is `200`.

Each launcher can be loaded from a `.desktop` file with `launcher_<name> = XXX.desktop` option, or configured manually with `launcher_icon_<name>`, `launcher_cmd_<name>` and `launcher_label_<name>` optiotns.

### `menu`

Provides a menu with a list of detected applications, a search bar and logout button.

#### `menu_icon`

Sets the name of the icon displayed on the panel. Leave empty to use wayfire's icon.

#### `menu_icon_size`

The size of the icon. The default value is `0`, following the panel’s.

#### `menu_item_icon_size`

The size of the icons of the applications in the launcher window. Defaults to `48`.

#### `menu_category_icon_size`

Size of the category icons in the launcher. Defaults to `48`.

#### `menu_item_spacing`

Space between menu launcher items. Defaults to `8`.

#### `menu_min_category_width`

Minimum width for categories. Defaults to `200`.

#### `menu_min_content_width`

Minimum width for the launcher applications list. Defaults to `500`.

#### `menu_min_content_height`

Minimum height for the launcher applications list. Defaults to `500`.

#### `menu_list`

Show the launcher window as a list. Defaults to `false`.

#### `menu_show_categories`

Show application caterogier

#### `menu_fuzzy_search`

Enable fuzzy search. Enabled by default.

#### `menu_logout_command`

Sets the logout command. Leave empty to use the `wf-panel`'s built-in logout interface with six buttons, which can be configured with the corresponding options:
 - `logout_command` — the default value is `wayland-logout`
 - `reboot_command` — the default value is `systemctl reboot`
 - `shutdown_command`­ — the default value is `systemctl poweroff`
 - `suspend_command` — the default value is `systemctl suspend`
 - `hibernate_command` — the default value is `systemctl hibernate`
 - `switchuser_command` — the default value is `dm-tool switch-to-greeter`

### `notifications`

This is a notifications center: it shows and stores desktop notifications. The "Do Not Disturb" mode can be toggled with a middle click.

Note that to use it, you may have to disable the notifications interface with xdg desktop portals. This may be done by adding `org.freedesktop.impl.portal.Notifications=none` to your portal configuration. For example, the following configuration tries to use the `wlr` portal first (for screencast), then the gtk, then any, BUT it never uses a portal backend for notifications interfaces :

```
# $XDG_CONFIG_DIR/xdg-desktop-portal/portals.conf
[preferred]
default=wlr;gtk;*
org.freedesktop.impl.portal.Notifications=none
```

#### `notifications_autohide_timeout`

Sets how long (in seconds) a new notification is being displayed to the user when the notification appears. The default value is `2.5`.

#### `notifications_critical_in_dnd`

Sets if critical notification are shown in "Do Not Disturb" mode. Enabled by default.

#### `notifications_icon_size`

Sets the icon size. The default value is `0`, following the panel’s.

### `network`

Displays the network connection information: a status icon and a text label. 

#### `network_status`

Sets the content of the label:
 - `none` — no text
 - `connection` — connection name (e.g. WiFi Network name)

#### `network_status_font`

Sets the font of the text. The default value is `default`. 

#### `network_icon_size`

Sets the size of the status icon. The default value is `0`, following the panel’s.

#### `network_icon_invert_color`

Sets if the status icon should be inverted. Disabled by default.

#### `network_status_use_color`

Sets if the text is colored. Disabled by default.

#### `network_onclick_command`

Sets the commend to be launched on click. The default value is `default` which opens the `gnome-control-center`'s connection section.

### `spacing`

Inserts spacing between widgets. It's a special widget: to use it, just append the amount of pixels you want as a padding to the word "spacing" and use it as a plugin. For example:
```ini
# inserts 4px of spacing between menu and launchers
widgets_left = menu spacing4 launchers
```

### `tray`

System tray: an area with icons provided by applications to interact with them from your panel. Left-click an item's icon to trigger its action, middle-click to trigger its secondary action, right-click to open its context menu. Implements [StatusNotifierItem](https://freedesktop.org/wiki/Specifications/StatusNotifierItem/) specification.

_Hint_: add `blueman-applet` and `nm-applet` to Wayfire's [autostart list](https://github.com/WayfireWM/wayfire/wiki/Configuration#autostart) to get bluetooth and network indicators in the tray.

#### `tray_icon_size`

Sets the size of the tray item's icons. The default value is `0`, following the panel’s.

#### `tray_spacing`

Number of rows (in horizontal panels) or columns (in vertical panels) in tray widget.

#### `tray_menu_on_middle_click`

"Swaps" middle-click and right-click so that middle-click opens an item's context menu and right-click triggers its secondary action. Disabled by default.

#### `prefer_symbolic_tray_icons`

Uses symbolic icons for system tray items when available.  Default is `false`

### `volume`

Displays the volume state. Shows a popup with a current volume level when it's changed.

#### `volume_display_timeout`

Sets the timeout in seconds for the popup with is displayed when the volume level is changed. The default value is `2.5`.

#### `volume_icon_size`

Sets the icon size. The default value is `0`, following the panel’s.

#### `volume_scroll_sensitivity`

Sensitivity for the scroll-to-change-volume. Accepts negative values. Defaults to `0.05`.

### `mixer`

Displays the volume state and shows an almost full-featured mixer on click.

The mixer allows for setting volume individually of apps, input and output devices, as well as selecting a default for the latter two.

Supports scrolling on the icon to change the volume and muting. The volume that is changed depends on the setting :

#### `mixer_quick_target_choice`

Accepts values `default_sink` for default output device, `default_source` for default input device and `last_change` for the last volume that changed. Defaults to `default_sink`.

#### `mixer_popup_on_change`

When the volume of the above described "quick target changes", a popup is shown. Set to this `false` to disable this behavior. Defaults to `true`.

#### `mixer_popup_timeout`

Number of seconds that the popup will appear for. Defaults to `2.5`.

#### `mixer_slider_length`

Change the length of the volume sliders. Defaults to `300`.

#### `mixer_scroll_sensitivity`

Multiplier to the volume change when scrolling. Default is `1`.

#### `mixer_invert_scroll`

Inverts which direction to scroll to lower/raise the volume. Defaults to `false`.

#### `mixer_icons_on_left`

By default, the icons to mute/set devices as default are on the right. Set to this `true` to show them on the left. Defaults to `false`.

#### `mixer_layout`

Type of layout in which to arrange the mixer. The `horizontal` and `vertical` styles are available. Defaults to `horizontal`.

#### `mixer_spacing`

Adjusts the spacing between elements of the mixer. Defaults to `8`.

#### `mixer_left_click_action`, `mixer_middle_click_action`, `mixer_right_click_action`

Actions to execute when pressing the left, middle and right clicks on the widget. Available actions are :
- `show_mixer` to pop up the whole mixer
- `mute_quick_target` to mute the volume decided by the `mixer_quick_target_choice` option
- `show_quick_target` to show a reduced volume control, for the volume decided by the `mixer_quick_target_choice` option

Please note muting is not available for the left click. Left click defaults to `show_mixer`, middle click to `mute_quick_target` and right click to `show_quick_target`.

#### `mixer_icon_size`

The size of the icons shown in the mixer and in the panel. The default value is `0`, following the panel’s.

#### `mixer_popup_icon_size`

The size of icons to be shown in the full mixer view. The default value is `0`, following the panel’s.

### `window-list`

Displays a list of buttons representing currently open windows. Left click the button to minimize/unminimize the window. Right click activates a basic context menu. Drag-and-move the buttons to rearrange them. Please note this widget doesn’t currently play nice to vertical panels.

#### `middle_click_close`

Use middle click to close windows. Defaults to `false`.

#### `window_list_size`

The horizontal size of the window-list. Defaults to 192.

#### `window_list_icon_size`

The size of the window list in the direction of the panel, but since it doesn’t really currently work with vertical panels, effectively the height. Defaults to `16`.

#### `window_list_live_window_previews`

Enable live window previews when hovering over application buttons in the window list instead of the title tooltip. Requires the compositor to support the ext-toplevel and toplevel capture protocols.

### workspace-switcher`

Requires the Wayfire IPC plugin to be enabled. Provides a representation of the workspaces and windows opened on them and allows switching between workspaces by clicking on their representation.

#### `workspace_switcher_mode`

The following modes are available:
- `row` (default) displays the current row of workspaces. Scrolling on the widget allows changing rows.
- `grid` displays all workspaces in a grid. At a high amount of vertical workspaces or small panel sizes, it can get hard to use.
- `grid_popover` similar to the `grid`, but the widget itself only shows a representation that, on click, pops out a popup containing the representation of the workspaces that can be navigated with.

#### `workspace_switcher_target_size.

The target height that the widget takes in the panel. The width is deduced by the output’s dimensions. In `grid_popover` mode, this is also the size that each output in the popup takes. Defaults to `0`, which matches the panel’s minimal size setting.

#### `workspace_switcher_render_views`

A toggle for the previously described representation of windows. Defaults to `true`.