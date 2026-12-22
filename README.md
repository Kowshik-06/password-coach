# Password Coach

A command-line tool that rates a password the way an attacker would try to guess it, and says how to make it stronger. It never shows, saves or sends a password.

**Built for:** Workora Cyber Security, Task 1 (Password Strength Checker)

## What it does

- Checks a password policy: length, the four kinds of character, and no user name inside
- Shows the simple character-set estimate next to a realistic one
- Finds common words (even with @ for a), sequences, repeats, keyboard rows, years and breached passwords
- Works out the cheapest way to guess the whole password, in bits and in time
- Rates it Weak, Moderate, Strong or Exceptional, with advice that never repeats the password
- Rates a whole practice file at once and saves the results without passwords

## Run it

1. Install Python 3.10 or newer.
2. Rate a password: `python coach.py` (nothing shows as you type).
3. Rate the practice passwords: `python coach.py --file data/practice-passwords.csv`.
4. Run the checks: `python check.py`.

## How I checked it

- `python check.py` passes all 15 checks supplied with the task.
- Ran `python coach.py --file data/practice-passwords.csv` and confirmed it rates all 21 practice entries and prints a summary without displaying any password.
- The practice run classified 16 as Weak, 2 as Moderate, 1 as Strong and 2 as Exceptional. The sample data is made up for this exercise.

## Use it responsibly

Test only your own passwords and the practice files. The tool never prints, saves or sends a password, and the practice lists in data/ are made up.

## Notes from the build

The main lesson is that character variety can make a simple meter look optimistic: common words, dates, sequences and reused passwords are much cheaper to guess. The hardest part was combining overlapping patterns so the estimate uses the cheapest complete path through the password. A real deployment would need a much larger, responsibly sourced password corpus and a carefully reviewed breach-check service; this exercise uses the supplied synthetic data only.
