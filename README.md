# OpenPrintBench

OpenPrintBench prints a JSON plan for slicing an STL or 3MF with Bambu Studio.
The plan records the input fingerprint, the detected slicer version and the
arguments you would pass to the slicer. You can compare two plans before
running either one.

The `doctor` command probes local installations of Bambu Studio and OrcaSlicer.
Only Bambu Studio supports planning in this version.

OpenPrintBench does not upload models, control printers, use Bambu Cloud,
request access tokens or load proprietary network plugins.

> [!IMPORTANT]
> OpenPrintBench is not affiliated with, endorsed by, or sponsored by Bambu Lab
> or the OrcaSlicer project. Product names are used only to describe
> interoperability with user-installed software.

## Status

Pre-alpha. A plan marked `planned` records the proposed command. It does
not create a sliced file or establish that a physical print succeeded.
See the [roadmap](docs/ROADMAP.md), [progress log](docs/PROGRESS.md) and
[criteria for reporting results](docs/PROMOTION.md).

## Quick start

Use Python 3.11 or newer and `uv`. Run the following commands from the
repository root. Install Bambu Studio locally before creating a plan.

```bash
uv sync
uv run openprintbench doctor
uv run openprintbench doctor --json
```

Check that `doctor` reports Bambu Studio as `available`. If it reports
`missing`, check the installation or pass the executable path to `plan`
with `--executable`. On Windows, verify the path yourself. The current
discovery check can accept a regular file as an executable.

For a 3MF with embedded printer, process and filament settings, replace
the input path with your project file.

```bash
uv run openprintbench plan \
  --slicer bambu \
  --input path/to/project.3mf \
  --output-dir runs/example \
  --output-name sliced.3mf
```

For a bare STL, supply separate machine, process and filament settings.

```bash
uv run openprintbench plan \
  --slicer bambu \
  --input path/to/model.stl \
  --output-dir runs/example \
  --machine-settings path/to/machine.json \
  --process-settings path/to/process.json \
  --filament-settings path/to/filament.json
```

Look for `"state": "planned"` in the JSON output. The `command` field is
an argument array. OpenPrintBench does not execute it. Add
`--manifest runs/example/plan.json` to save a copy of the plan.
The `--output-name` option names the proposed slice.

## Development

```bash
uv sync
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest -q --cov=openprintbench --cov-report=term-missing
uv build
```

## Project principles

- Local files stay local by default.
- Every result must identify its input, slicer version, and configuration.
- Planned, executed, and physically validated states are never conflated.
- Claims require machine-readable evidence plus a human-readable explanation.
- Upstream names, trademarks, and licenses remain clearly attributed.

## License

OpenPrintBench is available under the [MIT License](LICENSE). Interoperated
slicers retain their own licenses and are not redistributed by this project.
