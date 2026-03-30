# pbi-measure-compare

A complete runnable Python repo for comparing **two Power BI `.pbix` files**.

It extracts:
- measures from `DataModelSchema`
- direct measure bindings from `Report/Layout`
- likely-unused measures at the DAX layer
- measures that do not appear on any visual

It outputs:
- a **Word** report
- an **Excel** workbook

## What this repo does

Given two PBIX files, it will:
1. compare shared measures by key (`Table::Measure`)
2. flag identical vs changed DAX
3. list measures only in A or only in B
4. show where each directly-bound measure appears by **page** and **visual**
5. flag likely-unused measures in two different ways:
   - **DAX-unused**: empty expression, or hidden and not referenced by another measure
   - **Visual-unused**: not directly bound on any visual field well

## Important limitation

Visual usage detection is based on direct bindings from `singleVisual.prototypeQuery.Select` inside `Report/Layout`.
That means a measure can be used **indirectly** through another measure's DAX and still appear as **not on any visual** in this tool.

## Requirements

- Python 3.11+
- PBIX files saved from **Power BI Desktop**
- Enhanced metadata available in the PBIX so `DataModelSchema` exists

## Install

### Option 1: pip

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e .
```

### Option 2: uv

```bash
uv venv
.venv\Scripts\activate
uv pip install -e .
```

## CLI usage

```bash
pbi-measure-compare "C:\Reports\Sales_v1.pbix" "C:\Reports\Sales_v2.pbix" --output-folder "C:\Temp\pbix_compare"
```

You can also mix local paths and GitHub URLs:

```bash
pbi-measure-compare "C:\Reports\Sales_v1.pbix" "https://github.com/org/repo/blob/main/Reports/Sales_v2.pbix" --output-folder "C:\Temp\pbix_compare"
```

## Run the MCP server

```bash
python -m pbi_measure_compare.server
```

The server exposes two tools:
- `compare_pbix`
- `compare_pbix_github`

## Claude Desktop MCP example

Use the installed Python interpreter from your virtual environment.

```json
{
  "mcpServers": {
    "pbi-measure-compare": {
      "command": "C:/path/to/.venv/Scripts/python.exe",
      "args": ["-m", "pbi_measure_compare.server"]
    }
  }
}
```

## Run tests

```bash
pytest -q
```

## Repo layout

```text
src/pbi_measure_compare/
  __init__.py
  cli.py
  compare.py
  github_loader.py
  pbix_parser.py
  server.py
  writers.py
tests/
  test_pbix_parser.py
  test_end_to_end.py
```
