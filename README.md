# PFW Wrapper GUI

Local tools for USPTO Patent File Wrapper search and retrieval.

## Set up the Python environment

Run these PowerShell commands from the repository root. The first line creates
a local environment for a fresh checkout. Reuse an existing environment if
you have already set one up.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -c "import gui, tkinter; from pfw_client import PFWClient"
```

The last command checks the GUI and client imports without starting a window
or contacting the USPTO. The GUI requires Tkinter.

## Configure access

For live requests, supply `ODP_API_KEY` through your local process environment.
Keep the value out of shell history, tracked files and support messages.
To check for a nonempty setting without displaying it, run the following
command in the same PowerShell session.

```powershell
-not [string]::IsNullOrWhiteSpace($env:ODP_API_KEY)
```

This checks for a value only. The service determines access.

## Run GUI

```powershell
python .\gui.py
```

## Batch command status

At `81b23ef`, the [batch script](scripts/download_pfw.py) imports
`HTTPError` from the [package root](pfw_client/__init__.py), which exports
only `PFWClient`. Even `python -m scripts.download_pfw --help` stops at
the import. [Pull request #1](https://github.com/RobertMLayne/pro-patent/pull/1)
contains a proposed correction. Check the revision you are using before
relying on the batch command.

The script is designed to write section records as JSON. A documents
listing alone does not establish that any PDF was saved. Keep private
application lists and retrieved material outside this public repository.
The tracked `ids.txt` is a sample.

Only on a revision where the help command succeeds, the sample invocation
below requests live data and writes results to `out`. Run it from the
repository root. Choose a fresh output folder to preserve an earlier run.

```powershell
python -m scripts.download_pfw --outdir .\out --ids .\ids.txt
```

## Notes

- Both headers `X-API-KEY` and `USPTO-API-KEY` are added.
- When no query is supplied to search, the API returns the default top page.
