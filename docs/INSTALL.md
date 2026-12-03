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

## Getting the program

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Make sure you are in the right place in the terminal, because you will need that later. Once everything is done, you can install it.

Run this command:

pip install loglens

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
