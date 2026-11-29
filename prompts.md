# PROMPTS.md

Log of where the AI (Claude) was wrong and what I did about it. I add to this as I go.

## 1. Wrong Python version
Claude first told me to install Python 3.11. My laptop is Windows 8.1, which cannot run it. I installed Python 3.9.13 instead and checked it with `python --version`.

## 2. First booking code had no retry protection
The first version only stopped the same seat being booked twice. A retried request was not handled. I asked for retry safety and we added a saved request id, so a repeated request returns the first answer.

## 3. Notepad command did not work
Claude said `notepad app.py` would open the file. On my laptop it was not recognised, so I used the full path `c:\windows\notepad.exe app.py`.

## 4. My own copy mistakes
I made a typo ("requests" instead of "request") and left an extra dot at the end of a line. I found both by reading the error messages and fixed them myself.

## 5. First version missed the real requirements
I built from a short summary and missed that the task needs login, events with capacity, holds with a time limit, and ownership checks. I re-read the full problem statement and I am rebuilding to match it.
