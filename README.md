# vtds-base

The shared foundation library for the Virtual Test Development System
(vTDS) suite of tools. `vtds-base` contains the pieces that
[vtds-core](https://github.com/Cray-HPE/vtds-core/blob/main/README.md)
and every vTDS layer implementation have in common: the layer APIs, the
configuration merge and inheritance rules, template rendering, command
execution, logging and error reporting.

For an overview of vTDS, see the
[vTDS Core README](https://github.com/Cray-HPE/vtds-core/blob/main/README.md).

## Who Needs This Repository

Most people never install `vtds-base` directly. It is pulled in
automatically as a dependency of `vtds-core` and of each layer
implementation.

- **If you are designing a vTDS stack configuration**, read
  [Configuration Rules](#configuration-rules). The way configurations
  are merged and inherited is defined here and applies to every layer.
- **If you are developing a layer implementation or working on
  `vtds-core`**, read [What the Library Provides](#what-the-library-provides)
  and [Writing a Layer Implementation](#writing-a-layer-implementation).

## vTDS Layers in Brief

A vTDS is built from four layers, each implemented by a separate Python
package:

| Layer | Responsibility |
|---|---|
| Provider | Lowest-level resources: Virtual Blades and Blade Interconnects on a host provider (for example, GCP). |
| Platform | Preparing Virtual Blades (OS-level setup) to host a Cluster. |
| Cluster | Virtual Nodes and Virtual Networks running on the Virtual Blades. |
| Application | Installing and configuring an application on the Cluster. |

`vtds-base` defines the API that each layer must present to the rest of
the stack. This lets a layer use the layers below it without depending
on how they are implemented.

## Configuration Rules

A vTDS configuration is built by taking the base configuration of every
layer in the stack and applying one or more user-supplied overlays on
top. `vtds-base` implements the rules for doing so.

### How Overlays Are Merged

When an overlay is applied to a base configuration:

1. A key that exists in both and whose value is not a dictionary takes
   the overlay's value. **Lists are not merged.** An overlay list
   replaces the base list entirely.
2. A key that exists in both and whose values are both dictionaries is
   merged recursively using these same rules.
3. A key found only in the overlay is added.
4. A key found only in the base is kept.
5. If an overlay dictionary contains the reserved key `__replace_dict`,
   the value of that key replaces the base dictionary entirely, instead
   of being merged into it. The value may be of any type.

For example, with this base:

```yaml
node:
  packages: [a, b]
  settings:
    x: 1
    y: 2
```

and this overlay:

```yaml
node:
  packages: [c]
  settings:
    y: 3
```

the result is:

```yaml
node:
  packages: [c]
  settings:
    x: 1
    y: 3
```

and with this overlay instead:

```yaml
node:
  settings:
    __replace_dict:
      z: 9
```

the result is:

```yaml
node:
  packages: [a, b]
  settings:
    z: 9
```

### Inheritance Between Configuration Entries

Many layers describe their resources (Virtual Blades, Blade
Interconnects, Virtual Nodes and so on) as named entries that can
inherit from one another. Two keys control this:

- `parent_class` names another entry in the same set to inherit from.
  The entry is merged on top of its fully expanded parent using the
  merge rules above. Chains of any length are allowed. A circular chain
  is an error.
- `pure_base_class` marks an entry as a template that exists only to be
  inherited from. A pure base class is never instantiated. It is only
  inherited: an entry that derives from a pure base class is not itself
  a pure base class unless it says so.

A layer's base configuration usually contains template entries marked
`pure_base_class: true`. A working configuration must define at least
one entry that is not a pure base class.

## What the Library Provides

All of the following are importable from the `vtds_base` package.

| Area | Names | Purpose |
|---|---|---|
| Configuration | `read_config`, `merge_configs`, `expand_inheritance` | Read YAML (safe load) with contextual errors, apply the merge rules above, and expand `parent_class` inheritance. |
| Base configuration | `BaseConfiguration` | Reads a layer's packaged `config.yaml` (base configuration), its test overlay (`test_overlay.yaml`) and the base configuration as text. |
| Stack | `VTDSStack` | Loads the layer modules, creates the per-layer build directories, and runs each lifecycle phase across the layers. |
| Templates | `render_template_file`, `render_templated_tree`, `render_command_string` | Jinja rendering of single files, of every file matching a pattern in a tree, and of command strings. |
| Commands | `run` | A wrapper around `subprocess.run` that logs standard output and standard error to files and raises `ContextualError` on failure by default. |
| Logging | `logfile`, `log_paths` | Open log files (path, stream or none) and build the `logs/<name>-out.txt` and `logs/<name>-err.txt` paths in a build directory. |
| Errors and messages | `ContextualError`, `UsageError`, `error_msg`, `warning_msg`, `info_msg`, `write_out`, `write_err` | Exceptions and consistent message output. |
| Entrypoints | `entrypoint` | Wrapper for command-line `main` functions that turns `ContextualError` into an error message and exit status 1, and `UsageError` into a usage message. |

The layer API definitions are in `vtds_base.layers`.

## Writing a Layer Implementation

### Module Contract

`VTDSStack` imports each layer by Python module name and expects the
module to export two names:

- `LayerAPI` - a class implementing the layer's API (see below). It is
  constructed as `LayerAPI(stack, config, build_dir)` where `stack` is
  the `VTDSStack`, `config` is the fully resolved vTDS configuration
  and `build_dir` is the layer's private sub-directory of the vTDS build
  tree.
- `BaseConfig` - a class with no required constructor arguments that
  provides `get_base_config()`, `get_base_config_text()` and
  `get_test_overlay()`. `BaseConfiguration` in this package is a ready
  to use implementation.

### Layer Lifecycle

Every layer API derives from `LayerAPI` (in `vtds_base.layers.layerapi`)
and implements these methods:

| Method | When it runs |
|---|---|
| `consolidate()` | Finalizes the layer's configuration. This is where a layer may change the configuration of other layers. |
| `prepare()` | Prepares files and state. Runs before `validate`, `deploy` or `remove`. |
| `validate()` | Static checks of the configuration. Raise `ContextualError` on failure. |
| `deploy()` | Creates the layer's resources. |
| `remove()` | Releases the layer's resources. |

`VTDSStack` runs `consolidate`, `prepare`, `validate` and `deploy` from
the bottom of the stack to the top (Provider, Platform, Cluster,
Application) and runs `remove` from the top to the bottom. Layers not
present in the stack are skipped.

### Layer-Specific APIs

Each layer extends `LayerAPI` with the interface that layers above it
may use. Callers reach other layers through the `stack` object (for
example, `stack.get_provider_api()`).

| Layer | API class | Methods and objects provided |
|---|---|---|
| Provider | `ProviderAPI` | `get_virtual_blades`, `get_blade_interconnects`, `get_secrets`, `get_site_config`. The returned objects offer blade and interconnect information, secret storage, site configuration (name, NTP and DNS servers), and connections to blades (including SSH `copy_to`, `copy_from` and `run_command`). |
| Platform | `PlatformAPI` | `get_blade_venv_path`, `get_blade_python_executable`. |
| Cluster | `ClusterAPI` | `get_virtual_nodes`, `get_virtual_networks`. The returned objects offer node and network information, addressing and connections to nodes (including SSH operations). |
| Application | `ApplicationAPI` | No methods beyond `LayerAPI`. |

The object interfaces are defined in
`vtds_base/layers/provider/api_objects.py` and
`vtds_base/layers/cluster/api_objects.py`.

### Conventions

- Raise `ContextualError` (not a bare exception) for failures that
  should be reported to the user. `entrypoint` and `vtds-core` rely on
  it to produce clean error output.
- Run external commands with `run()` and put their output in
  `log_paths()` files in the layer's build directory so failures can be
  diagnosed.
- Keep a layer's base configuration complete and annotated.
  `vtds base_config` prints the annotated text to users designing an
  overlay.
- Ship a `test_overlay.yaml` if the layer needs one to be exercised in
  test configurations.

## Development

`vtds-base` requires Python 3.10 or later and depends on `jinja2` and
`pyyaml`.

The repository uses `nox` sessions for `lint` (pylint), `style`
(pycodestyle) and `test` (pytest with coverage); see `noxfile.py`. The
matching optional dependency groups in `pyproject.toml` (`lint`,
`style`, `test`, `ci` and `build`) install the tooling. GitHub workflows
for style, lint, tests, build and license checks run on pull requests
(see `.github/workflows`).

## License

MIT. See [LICENSE](LICENSE).
