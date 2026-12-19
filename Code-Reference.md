# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`d245727`](https://github.com/Ajimaru/OctoPrint-SwapXYZ/commit/d245727302438674ecfd417276ac05194c40a0e4)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_swapxyz`](#octoprint_swapxyz)

## Python

### `octoprint_swapxyz`

OctoPrint-SwapXYZ: swap the X and Y axes and reverse any axis for manual jogs.

#### class `SwapXYZPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`

Plugin that swaps X/Y and reverses axes for every jog sent through OctoPrint.

<details>
<summary>Methods (9)</summary>

**`on_plugin_enabled()`**

Called when the plugin is enabled; nothing to do.

**`on_plugin_disabled()`**

Called when the plugin is disabled; nothing to do.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`get_settings_defaults()`**

Return the default settings: swap X/Y on, no axis reversed.

**`get_template_configs()`**

Register the settings template with standard bindings.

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
