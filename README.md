# LogLens

LogLens is a local, command-line Python script that counts the records in a CSV log file, either in total or by log level (`INFO`, `WARN` or `ERROR`). It is written for undergraduate computing students and new technical interns who understand CSV files and have used a terminal, but have not used LogLens before.

LogLens only counts records. It does not diagnose system problems, and it does not repair or modify your files.

## Contents

- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Command options](#command-options)
- [Input format](#input-format)
- [Privacy and data handling](#privacy-and-data-handling)
- [Getting help](#getting-help)
  
## What you need

- Python 3.10 or newer. LogLens uses only the Python standard library, so there is nothing else to install.
- A CSV log file with the headers described in [Input format](#input-format). A sample file is included.

LogLens runs on your own computer. It does not use `pip install`, and it does not need a network connection.

## Quick start

1. Download the project from GitHub (**Code → Download ZIP**) and extract the ZIP file.
2. Open a terminal and go to the extracted folder that contains `loglens.py`. This folder is called the *repository root*.
3. Run LogLens on the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   You should see:

   ```text
   Records matching ERROR: 2
   ```

On some computers the Python launcher is `python3` or `py` instead of `python`. Use whichever works on yours.

For detailed setup, running LogLens on your own files, and troubleshooting, see the [installation guide](docs/INSTALL.md).

## Command options

Run all commands from the repository root.

| Option | Required? | Description |
|--------|-----------|-------------|
| `--file` | Yes | Path to the CSV file to read. |
| `--level` | No | Count only one log level: `INFO`, `WARN` or `ERROR` (uppercase). If you leave it out, all records are counted. |

To count all records in the sample file, omit `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

To list the valid options in your terminal:

```bash
python loglens.py --help
```

## Input format

Your CSV file needs a header row with these column names, spelled exactly as shown:

- `timestamp`
- `level`
- `message`

Log levels must be `INFO`, `WARN` or `ERROR`, in uppercase. A working example is [`data/sample_logs.csv`](data/sample_logs.csv).

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
