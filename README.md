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

## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
