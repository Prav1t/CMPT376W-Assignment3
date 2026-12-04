# LogLens Installation and Usage Guide

This guide walks you through getting LogLens onto your computer and running your first count. It is written for computing students and new technical interns who have used a terminal before but have not used LogLens.

For a short overview of the tool and a quick reference for its options, see the [README](../README.md).

By the end of this guide you will have:

1. Confirmed that your Python version is supported.
2. Downloaded the project files.
3. Run LogLens on the included sample data and checked the result.
4. Run LogLens on a log file of your own.

## Contents

- [Before you begin](#before-you-begin)
- [Step 1: Check your Python version](#step-1-check-your-python-version)
- [Step 2: Get the project files](#step-2-get-the-project-files)
- [Step 3: Open a terminal in the repository root](#step-3-open-a-terminal-in-the-repository-root)
- [Step 4: Test LogLens with the sample data](#step-4-test-loglens-with-the-sample-data)
- [Step 5: Run LogLens on your own log file](#step-5-run-loglens-on-your-own-log-file)
- [Troubleshooting](#troubleshooting)
- [Reporting a problem](#reporting-a-problem)

## Before you begin

Make sure you have:

- **Python 3.10 or newer.** Step 1 shows how to check.
- **A terminal** that you know how to open.
- **A CSV log file** with the headers `timestamp`, `level`, and `message` (only needed for Step 5).

There is nothing to install with `pip`. LogLens is a single script that uses only the Python standard library, so once you have the project files you can run it directly. It also works offline. LogLens never uploads your files, so you do not need a network connection after you have downloaded the project.

> **About the `python` command:** The commands in this guide start with `python`. On some computers the Python launcher is called `python3` or `py` instead. If `python` does not work, use whichever of those works on your computer for every command in this guide.

## Step 1: Check your Python version

In a terminal, run:

```bash
python --version
```

The output should show version 3.10 or higher, for example `Python 3.12.1`. If the version is lower than 3.10, or Python is not found, install a current version of Python from [python.org](https://www.python.org/downloads/) before you continue.

## Step 2: Get the project files

Choose **one** of these options.

### Option A: Download a ZIP file

1. Open this repository's page on GitHub.
2. Select the green **Code** button, then select **Download ZIP**.
3. Extract (unzip) the downloaded file to a location you can find easily.

The extracted folder is usually named after the repository with `-main` at the end. Some unzip tools create an extra folder level, so look inside until you find the folder that contains `loglens.py`.

### Option B: Clone with Git

If you have Git installed, you can clone the repository instead. On the repository page, select **Code** and copy the HTTPS URL, then run:

```bash
git clone <repository-URL>
```

Replace `<repository-URL>` with the URL you copied. Git creates a folder named after the repository.

## Step 3: Open a terminal in the repository root

The **repository root** is the top-level project folder, the one that contains `loglens.py`, `README.md`, and the `data` and `docs` folders. All LogLens commands must be run from here.

1. Open a terminal.
2. Change to the repository root with `cd`, replacing the placeholder with the real path to your folder:

   ```bash
   cd path/to/repository-root
   ```

3. Confirm you are in the right place by running:

   ```bash
   python loglens.py --help
   ```

   If you see a usage message that lists `--file` and `--level`, you are in the repository root. If you see an error saying the file `loglens.py` cannot be found, you are in the wrong folder. Go back to step 2 of this section.

## Step 4: Test LogLens with the sample data

Before using your own files, run LogLens on the sample file in `data/sample_logs.csv`. This confirms that everything works.

1. Count only the `ERROR` records:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

2. Count all records by leaving out `--level`:

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   Expected output:

   ```text
   Records matching ALL: 6
   ```

If your output matches, LogLens is working. If you see an error instead, go to [Troubleshooting](#troubleshooting).

## Step 5: Run LogLens on your own log file

### Prepare the file

Check that your CSV file meets these requirements:

- The first row contains the headers `timestamp`, `level`, and `message`, spelled exactly like that.
- Level values are `INFO`, `WARN`, or `ERROR`, in uppercase.

The sample file shows the expected layout:

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
```

You do not need to copy your file into the project folder. LogLens reads the file from wherever it is stored and does not change it.

### Run the command

From the repository root, run the following, replacing `path/to/your-log.csv` with the path to your file:

```bash
python loglens.py --file path/to/your-log.csv --level WARN
```

- `--file` is required. A relative path is read from the repository root, so you may find it easier to use the full path to your file.
- `--level` is optional. Use `INFO`, `WARN`, or `ERROR`, or leave it out to count every record.
- If your path contains spaces, put it in quotation marks, for example `--file "my logs/app.csv"`.

LogLens prints a single line, such as `Records matching WARN: 14`.

## Troubleshooting

Find the message you see in the left column of this table.

| Error message or symptom | Likely cause | How to fix it |
| --- | --- | --- |
| `python` is not recognized, or `command not found` | Your computer uses a different name for the Python launcher. | Try `python3` or `py` instead. If none work, install Python 3.10 or newer (see [Step 1](#step-1-check-your-python-version)). |
| `can't open file ... loglens.py` | The terminal is not in the repository root. | Change to the folder that contains `loglens.py` (see [Step 3](#step-3-open-a-terminal-in-the-repository-root)). |
| `the following arguments are required: --file` | The command did not include `--file`. | Put `--file` before the file path, for example `--file data/sample_logs.csv`. |
| `File not found: <path>` | The path is misspelled, or it is relative to a different folder. | Check the spelling, run the command from the repository root, or use the full path to the file. |
| `Cannot read file: <path>` | Your user account does not have permission to read the file. | Check the file's permissions, or copy the file to a folder you own and try again. |
| `CSV must contain timestamp, level, and message columns` | The header row is missing a required column or uses different names. | Rename the headers to exactly `timestamp`, `level`, and `message`. |
| `argument --level: invalid choice` | The level was not one of the accepted values, often because it was lowercase. | Use `INFO`, `WARN`, or `ERROR` in uppercase. |
| The count is `0` or lower than expected | Level values in your file do not exactly match the level you asked for (for example `error` or `WARNING`). | Make the level values in your file uppercase `INFO`, `WARN`, or `ERROR`. |

## Reporting a problem

If the troubleshooting table does not solve your problem, open an issue in this repository on GitHub. To help someone reproduce the problem, include:

- The exact command you ran.
- The full error message or output.
- Your Python version (from `python --version`) and operating system.
- A small, **made-up** CSV sample of two or three rows that still shows the problem.

> **Warning:** GitHub issues are public. Never attach or paste your real log files. Logs often contain usernames, IP addresses, hostnames, file paths, or access tokens. Replace any real values with placeholders before you share an example.
