# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`db61a8e`](https://github.com/Ajimaru/OctoPrint-SwapXYZ/commit/db61a8ece4d919a0f1e77ca6ac32037f7b6a703d)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_swapxyz`](#octoprint_swapxyz)

## Python

### `octoprint_swapxyz`

#### class `SwapXYZPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`

<details>
<summary>Methods (9)</summary>

**`on_plugin_enabled()`**

_No docstring._

**`on_plugin_disabled()`**

_No docstring._

**`get_update_information()`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`on_startup(host, port)`**

_No docstring._

**`wrap_printer_jog()`**

Route every jog through transform_jog.

Wrapping the printer's jog instead of rewriting G-code makes swap and reverse work
for every connection (serial, Moonraker, Bambu, ...) and every client that jogs.

**`transform_jog(axes, relative=True)`**

Return the jog's {axis: distance} with X and Y swapped and reversed axes flipped.

Reversing follows the axis that moves after swapping and applies to relative jogs
only; an absolute target position keeps its sign. Z is never swapped.

</details>
