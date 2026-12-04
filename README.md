# LogLens

LogLens is a small command-line Python script that counts the records in a CSV log file. You can count every record, or only the records at one log level (`INFO`, `WARN`, or `ERROR`).

This README gives you an overview of the tool and a quick reference for its options. If this is your first time running LogLens, follow the step-by-step [Installation and Usage Guide](docs/INSTALL.md) instead.

## Contents

- [Who this is for](#who-this-is-for)
- [What LogLens does and does not do](#what-loglens-does-and-does-not-do)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Command-line options](#command-line-options)
- [Input file format](#input-file-format)
- [Repository layout](#repository-layout)
- [Getting help](#getting-help)

## Who this is for

This documentation is written for computing students and new technical interns. We assume you know what a CSV file is and have typed commands in a terminal before. You do not need any prior experience with LogLens or with this repository.

## What LogLens does and does not do

LogLens **does**:

- Read a CSV log file on your own computer.
- Count all records, or only the records that match one log level.
- Print the count to the terminal.

LogLens **does not**:

- Change, repair, or rewrite your CSV file. It only reads it.
- Upload, send, or store your log data anywhere outside your computer.
- Diagnose system problems or explain why an error happened. It reports a count, nothing more.

## Requirements

- **Python 3.10 or newer.** LogLens uses only the Python standard library.
- **A terminal**, such as Terminal, PowerShell, or Command Prompt.
- **A CSV log file** with the column headers described in [Input file format](#input-file-format).

You do not need `pip`, a package install, third-party libraries, or a network connection.

## Quick start

1. Download or clone this repository. See [Step 2 of the guide](docs/INSTALL.md#step-2-get-the-project-files) if you are not sure how.
2. Open a terminal in the **repository root**, which is the folder that contains `loglens.py`.
3. Run LogLens on the included sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   You should see:

   ```text
   Records matching ERROR: 2
   ```

> **Note:** Depending on how Python was installed, your computer may use `python3` or `py` instead of `python`. If `python` is not recognized, replace it with one of those in every command.

## Command-line options

Run every command from the repository root.

```bash
python loglens.py --file <path-to-csv> [--level <LEVEL>]
```

| Option | Required? | What it does | Accepted values |
| --- | --- | --- | --- |
| `--file` | Yes | Path to the CSV log file to read. | Any file path, for example `data/sample_logs.csv` |
| `--level` | No | Counts only records at this level. If you leave it out, LogLens counts all records. | `INFO`, `WARN`, or `ERROR` (uppercase only) |
| `--help` | No | Shows the available options and exits. | None |

### Examples

Count only `ERROR` records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

```text
Records matching ERROR: 2
```

Count every record by leaving out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

List the options:

```bash
python loglens.py --help
```

## Input file format

The input must be a CSV file whose first row contains these three column headers, spelled exactly as shown:

| Column | Contents |
| --- | --- |
| `timestamp` | When the event happened |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` |
| `message` | A description of the event |

If any of these headers is missing or spelled differently (for example `date` or `severity`), LogLens stops with an error and does not count anything.

The `--level` option matches level values exactly, so a record marked `error` or `Error` will not be counted by `--level ERROR`. Keep level values uppercase in your file.

Here are the first few lines of the included sample file, [`data/sample_logs.csv`](data/sample_logs.csv):

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```

## Repository layout

```text
.
├── README.md             Project overview (this file)
├── loglens.py            The LogLens script
├── data/
│   └── sample_logs.csv   Sample log file for testing
└── docs/
    └── INSTALL.md        Step-by-step installation and usage guide
```

## Getting help

1. Check the [Troubleshooting section](docs/INSTALL.md#troubleshooting) of the guide. It lists the most common error messages and how to fix them.
2. Run `python loglens.py --help` to confirm the option names.
3. If the problem continues, open an issue in this repository. Follow the advice in [Reporting a problem](docs/INSTALL.md#reporting-a-problem).

> **Important:** GitHub issues are public. Do not attach real log files, because they can contain usernames, IP addresses, hostnames, or other sensitive details. Describe the problem and include a small, made-up example that shows it instead.
