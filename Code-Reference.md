# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`d50c834`](https://github.com/Ajimaru/OctoPrint-SwapXYZ/commit/d50c83427cf85b54988e70127e77195f175f44c2)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_swapxyz`](#octoprint_swapxyz)

**JavaScript:** [`octoprint_swapxyz/static/js/settings_help.js`](#octoprint_swapxyzstaticjssettings_helpjs)

## Python

### `octoprint_swapxyz`

OctoPrint-SwapXYZ: swap the X and Y axes and reverse any axis for manual jogs.

#### class `SwapXYZPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`

Plugin that swaps X/Y and reverses axes for every jog sent through OctoPrint.

<details>
<summary>Methods (11)</summary>

**`on_plugin_enabled()`**

Called when the plugin is enabled; nothing to do.

**`on_plugin_disabled()`**

Called when the plugin is disabled; nothing to do.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`get_settings_defaults()`**

Return the default settings: swap X/Y on, no axis reversed.

**`get_assets()`**

Return the script and styles of the settings' help icons.

**`get_template_configs()`**

Register the settings template with standard bindings.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`on_startup(host, port)`**

Wrap the printer's jog method once OctoPrint starts.

**`wrap_printer_jog()`**

Route every jog through transform_jog.

Wrapping the printer's jog instead of rewriting G-code makes swap and reverse work
for every connection (serial, Moonraker, Bambu, ...) and every client that jogs.

**`transform_jog(axes, relative=True)`**

Return the jog's {axis: distance} with X and Y swapped and reversed axes flipped.

Reversing follows the axis that moves after swapping and applies to relative jogs
only; an absolute target position keeps its sign. Z is never swapped.

</details>

## JavaScript

### `octoprint_swapxyz/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
