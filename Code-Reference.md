# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`8406dba`](https://github.com/Ajimaru/OctoPrint-SwapXYZ/commit/8406dbaccf8538f0b8f4adf2ddde5d616fe73c0e)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_swapxyz`](#octoprint_swapxyz)

## Python

### `octoprint_swapxyz`

#### class `SwapXYZPlugin`

Bases: `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`

<details>
<summary>Methods (8)</summary>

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

**`rewrite_jog(comm_instance, phase, cmd, cmd_type, gcode, subcode=None, tags=None, *args, **kwargs)`**

Replace X with Y or Y with X in gcode initiated by jog commands, and
reverse the direction of any axis configured for it.

**`reverse_axis(cmd, axis)`**

Flip the sign of the given axis in cmd, if it is configured for reversal.

</details>
