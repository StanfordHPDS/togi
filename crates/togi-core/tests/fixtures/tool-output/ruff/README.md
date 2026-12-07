# Recorded ruff output

Real output of **ruff 0.16.10** (the version pinned in `src/tools/versions.rs`),
recorded by running ruff against the files in `input/`. The python adapter's
parsing is tested against these files so the tests stay offline and
deterministic.

One sanitization: `ruff check --output-format json` reports absolute file
paths, so the recording directory prefix was rewritten to `/project`.
Everything else is byte-for-byte what ruff produced.

| File | Command | Exit |
|---|---|---|
| `format-check-mixed.txt` | `ruff format --check --output-format=concise misformatted.py clean.py notebook.ipynb` (stdout) | 1 |
| `format-check-concise.txt` | `ruff format --check --output-format=concise misformatted.py dir/notebook.ipynb` (stdout; `notebook.ipynb` copied into a `dir/` subdirectory) | 1 |
| `format-check-clean.txt` | `ruff format --check --output-format=concise clean.py` (stdout) | 0 |
| `format-write-mixed.txt` | `ruff format misformatted.py clean.py notebook.ipynb` (stdout) | 0 |
| `format-check-error.stdout.txt` | `ruff format --check --output-format=concise syntax_error.py` (stdout; stderr was empty) | 2 |
| `format-check-error-mixed.stdout.txt` | `ruff format --check --output-format=concise misformatted.py syntax_error.py` (stdout; stderr was empty) | 2 |
| `check-violations.json` | `ruff check --output-format json violations.py clean.py notebook.ipynb` (stdout) | 1 |
| `check-clean.json` | `ruff check --output-format json clean.py` (stdout) | 0 |
| `check-fix-remaining.json` | `ruff check --fix --output-format json fixme.py` (stdout; `fixme.py` was a copy of `violations.py` — the safe F401 fix was applied to the file, the unfixable F821 finding remained) | 1 |
| `check-syntax-error.json` | `ruff check --output-format json syntax_error.py` (stdout) | 1 |

Every run also passed `--no-cache`, as togi does. `--output-format=concise`
is what togi passes to `ruff format --check`: from ruff 0.16 the default
check output is a full source diff rather than one line per file.

Compared with ruff 0.14, ruff 0.16 reports these inputs differently:

- `ruff format --check` reports a file it cannot parse on **stdout** and
  leaves stderr empty (ruff 0.14 printed `error: Failed to parse ...` on
  stderr);
- the default rule set is larger: `I001` (unsorted imports) now fires on the
  notebook, while `E711` (comparison to `None`) is no longer enabled by
  default, so it is gone from `check-violations.json` and
  `check-fix-remaining.json`;
- the JSON adds `name` and `severity` fields (every finding here is
  `"severity": "error"`).

## ruff 0.14.0

Projects can still pin ruff 0.14 in `togi.toml`, so these earlier
recordings stay checked in, byte-for-byte as recorded by **ruff 0.14.0**
(the commands above without `--output-format=concise`):

| File | Command | Exit |
|---|---|---|
| `format-check-mixed-ruff-0.14.0.txt` | `ruff format --check misformatted.py clean.py notebook.ipynb` (stdout) | 1 |
| `format-check-error-ruff-0.14.0.stderr.txt` | `ruff format --check syntax_error.py` (stderr) | 2 |
| `check-violations-ruff-0.14.0.json` | `ruff check --output-format json violations.py clean.py notebook.ipynb` (stdout) | 1 |

To re-record (e.g. after a ruff version bump), run the commands above with the
pinned ruff (`uvx ruff@<version>`) from a scratch copy of `input/` and rewrite
the absolute path prefix to `/project`.
