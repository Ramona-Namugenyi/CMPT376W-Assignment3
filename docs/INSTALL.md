# Installing and Running LogLens

This guide walks you through downloading LogLens, running it on the included sample file, and then running it on your own log file. For a short overview of the tool, see the [README](../README.md).

## Who this guide is for

This guide is for undergraduate computing students and new technical interns. It assumes that you know what a CSV file is and have used a terminal, but it does not assume you have used LogLens or seen this repository before.

## Before you begin

You will need:

- **Python 3.10 or newer.** LogLens uses only the Python standard library, so there is nothing else to install.
- **A terminal** where you can type commands.
- **A CSV log file** to count. The repository includes a sample.

LogLens runs entirely on your computer. It does not upload your data, and it does not need a network connection once you have downloaded it.

## Step 1: Download LogLens

1. Open the project's page on GitHub.
2. Select **Code → Download ZIP**.
3. Extract the ZIP file to a folder you can find easily.

## Step 2: Open the repository root in your terminal

The *repository root* is the extracted folder that contains `loglens.py`, along with `README.md`, `data/` and `docs/`. You should be able to see `loglens.py` when you open this folder. Run every command in this guide from the repository root.

1. Open a terminal.
2. Change to the repository root:

   ```bash
   cd path/to/extracted-folder
   ```

   Replace `path/to/extracted-folder` with the location of the extracted folder on your computer.

## Step 3: Run LogLens on the sample file

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

If you see this, LogLens is working. To count every record, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

On some computers the Python launcher is `python3` or `py` instead of `python`. Use whichever works on yours.

## Step 4: Run LogLens on your own file

1. Check that your CSV has a header row with exactly these column names: `timestamp`, `level` and `message`.
2. Check that the log levels are `INFO`, `WARN` or `ERROR`, in uppercase.
3. Run LogLens, replacing the path with the location of your file:

   ```bash
   python loglens.py --file path/to/your-log.csv --level ERROR
   ```

   `--file` is required. `--level` is optional: if you leave it out, all records are counted. See [Command options](../README.md#command-options) in the README for details.

LogLens reads your file but never changes it.

## Troubleshooting

- **The file is not found:** Make sure your terminal is in the repository root (the folder containing `loglens.py`) and that the path after `--file` is correct.
- **`python` is not recognized:** Try `python3` or `py` instead.
- **LogLens will not start:** Check that you are using Python 3.10 or newer.
- **The results are not what you expect:** Check that your column headers are exactly `timestamp`, `level` and `message`, and that levels are uppercase (`ERROR`, not `error`).
- **You are not sure which options are valid:** Run `python loglens.py --help`.

## Getting help

If these steps do not solve the problem, [open an issue on GitHub](https://github.com/Ramona-Namugenyi/CMPT376W-Assignment3/issues) and include:

- your operating system and Python version
- the exact command you ran
- the full error message

**Do not post private or sensitive log data in a public issue.** Describe the problem and, if an example would help, include a short, sanitized sample with sensitive details removed.
