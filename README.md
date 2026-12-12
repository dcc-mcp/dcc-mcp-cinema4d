# DCC Buddy for Cinema 4D

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-mcp-cinema4d-dark.svg">
    <img src="docs/assets/dcc-mcp-cinema4d.svg" alt="DCC Buddy for Cinema 4D" width="600">
  </picture>
</p>

Typed Cinema 4D document automation for DCC Buddy, executed through Maxon's licensed
headless `c4dpy` runtime.

![Typed primitives assembled, validated, rendered, and prepared for interchange through Cinema 4D](docs/images/dcc-mcp-cinema4d-showcase.webp)

_Illustrative workflow limited to the adapter's implemented primitive, transform, validation, render, and interchange operations; generated source is retained in `docs/images/dcc-mcp-cinema4d-showcase-source.png`._

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-cinema4d** — Cinema 4D adapter for typed headless modeling, interchange,
inspection, and rendering.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Use Cinema 4D with AI agents

Install the official [DCC Buddy Agent Skill](https://github.com/dcc-mcp/dcc-mcp-agent-plugins#install),
start a licensed Cinema 4D host with this adapter enabled, and confirm the
instance is registered:

```bash
dccmcp list
```

The result must include a `c4d` adapter. If it does not, run `dccmcp doctor` to
inspect the connection before configuring the host. See the
[adapter connection guide](https://github.com/dcc-mcp/dcc-mcp-agent-plugins#adapter-connection-troubleshooting)
for recovery steps.

## Capabilities

- Discover and report the real Cinema 4D, Python, and API versions.
- Create, inspect, validate, and atomically copy `.c4d` documents.
- Add typed cube, sphere, cylinder, cone, torus, and plane primitives.
- Set absolute translation, HPB rotation, and scale; remove named objects safely.
- Import C4D, OBJ, FBX, glTF/GLB, STL, Alembic, Collada, and 3DS geometry when
  the installed Cinema 4D runtime provides the corresponding importer.
- Export full documents to C4D, OBJ, FBX, glTF/GLB, STL, Alembic, or Collada
  when the installed runtime provides the corresponding exporter.
- Render bounded PNG and JPEG images without a GUI.

The adapter never accepts arbitrary Python source. Every host call executes a packaged,
allowlisted driver in a fresh `c4dpy` process with bounded paths, timeouts, output streams,
and response size. Document mutations use a staged file and atomically replace the durable
document only after a successful host operation.

OBJ import and export form the production-validated interchange baseline. Other formats
are runtime-dependent; `get_capabilities` reports this boundary and unavailable optional
importers or exporters fail with a format-specific error.

## Requirements

- A licensed Cinema 4D build in the declared compatibility matrix, with a
  matching `c4dpy` that can run the Python 3 driver. The matrix currently
  declares R23 through 2026 as driver-compatible; verify the selected host.
- Python 3.9 or newer for the DCC Buddy service.
- `dcc-mcp-core>=0.22.2,<1.0.0` in the same Python distribution.

Maxon documents that `c4dpy` is a headless Cinema 4D instance capable of loading,
constructing, saving, and rendering scenes, but it requires a real Cinema 4D installation
and license.

## Two interpreters

The adapter spans two Python runtimes. Most setup confusion comes from mixing them up:

| Side | Interpreter | Floor | Runs |
| --- | --- | --- | --- |
| Service | the Python the adapter is installed into | 3.9 | MCP server, `install`/`doctor`/`verify`, path and timeout policy, bridge |
| Host | the Python **inside `c4dpy`** | 3 | the packaged driver, which imports `c4d` and touches the scene |

The service floor is this package's `requires-python`. The host interpreter is
the one shipped inside the selected `c4dpy`. The matrix expects R21 and R22 to
use Python 2.7, which cannot run the packaged driver, and declares R23 as the
first driver-compatible release line. These release-to-interpreter mappings
have not been executed on a licensed host; the install SOP's R21 build floor
alone does not establish that a host is usable.

`doctor --json` reports both: `checks.runtime.python_version` is the host side, and
`plan.python.version` is the service side.

## Host versions and read-back

Declared support lives in `src/dcc_mcp_cinema4d/compat_matrix.json`, shipped in the wheel
and keyed on the integer from `c4d.GetC4DVersion()`. `doctor` and `verify` embed the
verdict as `host_matrix`; a build outside the matrix is rejected explicitly rather than
treated as "close enough".

Every mutating tool reads its change back before reporting success — document mutations
against the reopened document, exports against their format signature, renders against the
requested dimensions — and a mismatch raises an error naming the tool, the check, both
values, and the Cinema 4D build.

CI runs `pytest -m "not cinema4d"`, so its evidence is **contract level**: the read-back
logic is proven, Cinema 4D's behaviour is not. Host-level evidence comes only from the
opt-in real-host test on a licensed machine. See [`install.md`](install.md).

## Install

The `dccmcp` CLI is the standard control path for shell-capable agents and the
recommended way to install and enable this adapter. `dcc-mcp-cli` remains a
compatibility alias; use `dccmcp` in new setup and automation.

### Install or update the CLI

Install the latest official release with the platform installer:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` stages the latest CLI for the next launch; it does not update a running
`dcc-mcp-server`, which must be upgraded in its own environment. See the
[CLI reference](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/docs/guide/cli-reference.md)
for gateway profiles and remote deployment.

### Enable the adapter

Install the adapter wheel into the Python distribution that will host the MCP
service, then plan and execute the licensed host setup. This is the only
pip-based step and it applies to the **service side** only; the Cinema 4D host
itself must be installed through Maxon's supported process.

```bash
python -m pip install dcc-mcp-cinema4d
dcc-mcp-cinema4d plan --target install --c4dpy <absolute-c4dpy-path> --json
dcc-mcp-cinema4d install --c4dpy <absolute-c4dpy-path> --json --yes
```

Point the service at the licensed runtime and the allowed workspace before
starting the adapter:

```powershell
$env:DCC_MCP_CINEMA4D_C4DPY = "C:\Program Files\Maxon Cinema 4D 2026\c4dpy.exe"
$env:DCC_MCP_CINEMA4D_ALLOWED_ROOTS = "D:\projects;D:\exports"
dcc-mcp-cinema4d
```

Verify readiness with the standalone check:

```bash
dcc-mcp-cinema4d verify --c4dpy <absolute-c4dpy-path> --json
```

Lifecycle execution binds the exact Maxon product/file identity, digest, selected
Python distribution, live PID/start token, and adapter-owned receipt. The
default allowed root is the adapter's current working directory. See
[`install.md`](install.md) for the full install SOP contract.

## Agent workflow

`dccmcp` is the standard control path for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available for
agent sessions. IDE users may use the MCP endpoint. Prefer typed skills and tools
over raw scripts.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "Cinema 4D status" --dcc-type c4d
dccmcp describe c4d.<id>.get_status
dccmcp call c4d.<id>.get_status --json '{}'
```

Load `cinema4d-modeling` only when modeling, interchange, or rendering tools are
needed. Use `--wait` for document operations because they run as bounded
asynchronous jobs. For post-task improvement, route calls with
`--require-gateway --agent-session-id <task-id>` and query
`dccmcp stats --range 24h --session-id <task-id>`; direct local MCP calls are not
included in gateway statistics.

## Development

```bash
python -m pip install -e ".[dev]"
python -m ruff check src tests
python -m ruff format --check src tests
python -m pytest -m "not cinema4d"
python -m build
python -m twine check dist/*
```

Real-host acceptance requires a licensed `c4dpy`; CI intentionally does not mock a Maxon
license. On a licensed machine:

```bash
C4D_TEST_EXECUTABLE=/path/to/c4dpy python -m pytest -m cinema4d
```

That is the only host-level evidence this adapter produces, and it is opt-in precisely
because the license cannot be provisioned on a hosted runner.

Official references: [c4dpy manual](https://developers.maxon.net/docs/py/2025_1_0/manuals/manual_py_c4dpy.html),
[Cinema 4D Python SDK](https://developers.maxon.net/docs/py/index.html).
