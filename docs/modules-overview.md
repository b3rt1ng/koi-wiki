# Module Development - Overview

Koi modules are self-contained Python classes that extend `KoiModule`. Each module represents one capability (enumeration, file transfer, pivoting, etc.) and is automatically discovered by the framework. Built-in modules live in `src/koi/modules/`, and you can also load external modules from anywhere on disk with the `import` command.

A module gets a live `Session` object injected at construction time. Through the base class it has access to helpers for executing remote commands, transferring files, printing output, and managing the connection, without ever touching the raw socket directly.

---

## The Blueprint

`KoiModule` (defined in `blueprint.py`) is the abstract base class every module must inherit from. It handles argument parsing, provides all helpers, and enforces the single entry point `run()`.

```python
from koi.modules.blueprint import KoiModule

class MyModule(KoiModule):
    name        = "my_module"
    description = "Does something cool."

    def run(self) -> None:
        result = self.exec("whoami")
        self.ok(f"Running as: {result.stdout.strip()}")
```

Save it as `src/koi/modules/my_module.py`, or anywhere on disk and load it with `import /path/to/my_module.py`. Built-in modules in `src/koi/modules/` are auto-discovered on startup, or immediately with `reload`.

!!! note "Filename vs Module Name"
    The **filename** doesn't have to match the module's `name` attribute. The framework uses dynamic module discovery (`pkgutil`) to find all Python files, then inspects each one for `KoiModule` subclasses. The `name` attribute is what matters, that's the CLI identifier (`run <name> <id>`). For example, `get_users.py` defines a module with `name = "users"`, called as `run users <id>`.

---

## Class Attributes

Declared at class level, these define the module's identity and behaviour in the CLI:

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `str` | Yes | Identifier used to call the module (`run <name> <id>`) |
| `description` | `str` | Yes | One-line summary shown in `modules` |
| `usage` | `str` | No | Longer help shown when the module is called incorrectly |
| `category` | `str` | No | Grouping label in the UI (`"Enumeration"`, `"Pivoting"`) |
| `platform` | `str` or `list[str]` | No | Supported OS types, see [Platform Targeting](#platform-targeting) |
| `arguments` | `list[dict]` | No | Argument definitions, see [Argument Parsing](#argument-parsing) |
| `external_resources` | `list[dict]` | No | External files the module fetches, see [External Resources](#external-resources) |

---

## Lifecycle

```
KoiModule.__init__(session, args)
  └─ _parse_args()    # builds self.args from self.arguments + raw CLI args
       └─ run()       # your code - called by the framework
```

Never override `__init__`. Put all logic in `run()`.

---

## Argument Parsing

Arguments are declared under the `arguments` class attribute. Each dict mirrors `argparse.add_argument`, plus a mandatory `"flags"` key.

```python
arguments = [
    # Positional
    {
        "flags": ["remote_path"],
        "help":  "Path on the remote target",
        "nargs": "+",
    },
    # Optional flag
    {
        "flags":   ["-o", "--output"],
        "default": None,
        "help":    "Local output path",
    },
    # Boolean flag
    {
        "flags":   ["-a", "--all"],
        "action":  "store_true",
        "default": False,
        "help":    "Show all items",
    },
]
```

Arguments are then accessible via `self.args`:

```python
def run(self) -> None:
    path = " ".join(self.args.remote_path)
    out  = self.args.output
    all_ = self.args.all
```

---

## Platform Targeting

The `platform` attribute controls which session types can run the module.

| Value | Description |
|-------|-------------|
| `"any"` | Works on all sessions (default) |
| `"linux"` | Linux shell only |
| `"windows_ps"` | Windows PowerShell only |
| `"windows_cmd"` | Windows cmd.exe only |
| `["linux", "windows_ps"]` | Both Linux and Windows PS |

If the session OS doesn't match, the module is rejected before running.

Inside `run()`, branch on `self.session.os_type` for cross-platform modules:

```python
def run(self) -> None:
    if self.session.os_type == "linux":
        self._run_linux()
    else:
        self._run_windows()
```

---

## External Resources

If your module fetches files from the internet (a tool binary, a script, a GitHub release), declare them under `external_resources`. Each entry is a dict with `name`, `url`, and `cache_key`:

```python
external_resources = [
    {
        "name":      "linpeas.sh",
        "url":       "https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas.sh",
        "cache_key": "linpeas.sh",
    },
]
```

`koi --local-prepare` walks every module's `external_resources` and downloads each one into `~/.koi/cache/` under its `cache_key`. After that, `koi --local` runs the module entirely from the cache with no outbound traffic. Modules that never fetch anything can leave this attribute out.

Fetch the file at runtime with `fetch_or_cache(url, cache_key)` (see [File Transfer](modules-transfer.md#local-cache)) so it uses the cached copy when present and downloads it otherwise.

---

## Your First Module

```python
from koi.modules.blueprint import KoiModule


class HelloModule(KoiModule):
    name        = "hello"
    description = "Say hello from the remote machine."
    usage       = "hello <id>"
    category    = "Example"
    platform    = "linux"

    def run(self) -> None:
        with self.spinner("Running whoami..."):
            result = self.exec("whoami")

        if not result.success:
            self.err("Could not run whoami.")
            return

        self.box("Hello from the target", {
            "user": result.stdout.strip(),
            "host": self.session.addr[0],
        })
```

Save it as `src/koi/modules/hello.py` and run `reload`, or save it anywhere and run `import /path/to/hello.py`.
