# Number Guessing Game

**Cognifyz Technologies – Software Development Internship**
**Task 1 – Level 1 (Beginner)**

A simple text-based number guessing game written in Python. The computer picks a secret number between 1 and 20, and the player has 5 attempts to guess it.

---

## 1. Project Structure

```
Cognifyz_Task_1/
├── number_guessing_game.py   # Complete source code (the Task 1 submission)
├── index.html                # Optional browser version of the game (deployed on Vercel)
├── README.md                 # This documentation
├── .gitignore                # Files Git should ignore
└── screenshots/              # Terminal screenshots (add your own, see Section 9)
```

## 2. Features (Task Requirements)

| # | Requirement | How it is done |
|---|-------------|----------------|
| 1–2 | Python + `random` module, number 1–20 | `random.randint(1, 20)` |
| 3 | 5 attempts | `MAX_ATTEMPTS = 5` |
| 4 | Accept user input | `input()` |
| 5 | Correct guess → congratulations | `if guess == secret_number` |
| 6 | Too low message | `elif guess < secret_number` |
| 7 | Too high message | `else` |
| 8 | `if / elif / else` | Used for comparing the guess |
| 9 | `while` loops | Game loop and play-again loop |
| 10 | `try-except` | Catches `ValueError` from `int()` |
| 11 | Invalid / out-of-range inputs do not cost attempts | `continue` runs *before* `attempts_used += 1` |
| 12 | Play again | `ask_play_again()` |
| 13 | Show answer on loss | Printed after the loop if `has_won` is `False` |

The only library used is `random` (built into Python).

## 3. Source Code

See [`number_guessing_game.py`](number_guessing_game.py). It has three functions:

- `play_game()` – plays one round
- `ask_play_again()` – asks "yes/no" until a valid answer is given
- `main()` – shows the welcome message and repeats rounds while the player wants to play

## 4. Program Logic Explained

1. **Settings.** `MIN_NUMBER`, `MAX_NUMBER` and `MAX_ATTEMPTS` are constants at the top, so they are easy to find and change.
2. **Secret number.** At the start of each round, `random.randint(1, 20)` picks the secret number.
3. **Game loop.** `while attempts_used < MAX_ATTEMPTS and not has_won` keeps the round running until the player wins or uses all 5 attempts.
4. **Input validation.**
   - `int(input(...))` is placed inside `try`. If the player types text, a decimal or nothing, Python raises `ValueError`; the `except` block prints a message and uses `continue`.
   - If the number is outside 1–20, a message is printed and `continue` is used.
   - In both cases `continue` jumps back to the top of the loop **before** `attempts_used` is increased, so no attempt is lost.
5. **Counting.** Only a valid guess increases `attempts_used`.
6. **Comparing.** `if / elif / else` checks equal, too low, or too high.
7. **Losing.** If the loop ends and `has_won` is still `False`, the correct number is displayed.
8. **Play again.** `main()` calls `ask_play_again()` after every round. It accepts `yes`/`y`/`no`/`n` (any letter case) and asks again for anything else.
9. **Safe exit.** If the player presses Ctrl+C (or Ctrl+Z then Enter on Windows), the game ends politely instead of showing a Python error.

## 5. Algorithm

```
START
  Display welcome message
  REPEAT
    secret_number  = random number from 1 to 20
    attempts_used  = 0
    has_won        = False

    WHILE attempts_used < 5 AND has_won is False
      Ask the player for a guess
      IF the input is not a whole number
         Show "Invalid input" message
         GO BACK to the start of the loop (attempt NOT counted)
      IF the guess is less than 1 or greater than 20
         Show "Out of range" message
         GO BACK to the start of the loop (attempt NOT counted)

      attempts_used = attempts_used + 1

      IF guess == secret_number
         Show congratulations; has_won = True
      ELSE IF guess < secret_number
         Show "Too low! Try a higher number."
      ELSE
         Show "Too high! Try a lower number."
    END WHILE

    IF has_won is False
       Show "Game over" and the correct number

    Ask "Do you want to play again?" (repeat until yes/no is entered)
  UNTIL the player answers no
  Display goodbye message
END
```

## 6. Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Show welcome message]
    B --> C[Generate secret number 1-20<br/>attempts_used = 0, has_won = False]
    C --> D{attempts_used < 5<br/>AND not has_won?}
    D -- No --> L{has_won?}
    D -- Yes --> E[/Read player's guess/]
    E --> F{Whole number?}
    F -- No --> G[Show invalid input message<br/>attempt NOT counted] --> D
    F -- Yes --> H{Between 1 and 20?}
    H -- No --> I[Show out of range message<br/>attempt NOT counted] --> D
    H -- Yes --> J[attempts_used = attempts_used + 1]
    J --> K{Compare guess<br/>with secret}
    K -- Equal --> K1[Show congratulations<br/>has_won = True] --> D
    K -- Lower --> K2["Show 'Too low! Try a higher number.'"] --> D
    K -- Higher --> K3["Show 'Too high! Try a lower number.'"] --> D
    L -- No --> M[Show Game Over<br/>and the correct number] --> N
    L -- Yes --> N{Play again?<br/>yes / no}
    N -- Yes --> C
    N -- No --> O[Show goodbye message]
    O --> P([End])
```

*(The diagram renders automatically on GitHub and in VS Code with a Mermaid extension. You can also paste the code into https://mermaid.live to export a PNG for the `screenshots/` folder.)*

## 7. Sample Program Output

The transcripts below come from real runs of the program. The secret number was fixed to 13 so the output is reproducible, and the typed inputs are shown after each prompt.

**Example 1 – Win (with invalid and out-of-range inputs that do not use attempts)**

```
========================================
      WELCOME TO THE NUMBER GUESSING GAME
========================================

I'm thinking of a number between 1 and 20.
You have 5 attempts to guess it.

Attempt 1 of 5 - Enter your guess: abc
Invalid input! Please enter a whole number.
(No attempt used. You still have 5 attempts left.)

Attempt 1 of 5 - Enter your guess: 25
Out of range! Please enter a number between 1 and 20.
(No attempt used. You still have 5 attempts left.)

Attempt 1 of 5 - Enter your guess: 10
Too low! Try a higher number.
Attempts left: 4

Attempt 2 of 5 - Enter your guess: 17
Too high! Try a lower number.
Attempts left: 3

Attempt 3 of 5 - Enter your guess: 13
Congratulations! You guessed the number 13 in 3 attempt(s)!

Do you want to play again? (yes/no): no

Thanks for playing. Goodbye!
```

**Example 2 – Loss (correct answer is displayed)**

```
========================================
      WELCOME TO THE NUMBER GUESSING GAME
========================================

I'm thinking of a number between 1 and 20.
You have 5 attempts to guess it.

Attempt 1 of 5 - Enter your guess: 2
Too low! Try a higher number.
Attempts left: 4

Attempt 2 of 5 - Enter your guess: 5
Too low! Try a higher number.
Attempts left: 3

Attempt 3 of 5 - Enter your guess: hello
Invalid input! Please enter a whole number.
(No attempt used. You still have 3 attempts left.)

Attempt 3 of 5 - Enter your guess: 8
Too low! Try a higher number.
Attempts left: 2

Attempt 4 of 5 - Enter your guess: 19
Too high! Try a lower number.
Attempts left: 1

Attempt 5 of 5 - Enter your guess: 20
Too high! Try a lower number.

Game over! You have used all 5 attempts.
The correct number was 13.

Do you want to play again? (yes/no): maybe
Please type 'yes' or 'no'.

Do you want to play again? (yes/no): no

Thanks for playing. Goodbye!
```

## 8. Test Cases and Results

Each test was run automatically against the real program. The secret number was fixed so the expected result is predictable (secret = 10 unless stated).

| ID | Test | Input sequence | Expected result | Result |
|----|------|----------------|-----------------|--------|
| TC01 | Correct on first try | `10`, `no` | Congratulations, "1 attempt" | PASS |
| TC02 | Guess too low | `5`, `10`, `no` | "Too low! Try a higher number." | PASS |
| TC03 | Guess too high | `15`, `10`, `no` | "Too high! Try a lower number." | PASS |
| TC04 | Win on last (5th) attempt | `1`,`2`,`3`,`4`,`10`, `no` | Congratulations, "5 attempts" | PASS |
| TC05 | Lose after 5 wrong guesses | `1`,`2`,`3`,`4`,`5`, `no` | "Game over" and "The correct number was 10." | PASS |
| TC06 | Text input is not counted | `abc`,`1`,`2`,`3`,`4`,`10`, `no` | Invalid message; still wins on attempt 5 | PASS |
| TC07 | Empty input is not counted | *(Enter)*, `10`, `no` | Invalid message; wins in 1 attempt | PASS |
| TC08 | Decimal input is not counted | `3.5`, `10`, `no` | Invalid message; wins in 1 attempt | PASS |
| TC09 | Out-of-range (`0`, `21`, `-4`) not counted | `0`,`21`,`-4`,`10`, `no` | 3 out-of-range messages; wins in 1 attempt | PASS |
| TC10 | Many invalid inputs, still 5 real attempts | `x`,`99`,`y`,`0`,`1`,`2`,`3`,`4`,`5`, `no` | 2 invalid + 2 out-of-range messages, then game over with answer | PASS |
| TC11 | Lower boundary accepted (secret = 1) | `1`, `no` | Congratulations | PASS |
| TC12 | Upper boundary accepted (secret = 20) | `20`, `no` | Congratulations | PASS |
| TC13 | Play again = yes | `10`, `yes`, `10`, `no` | Two rounds played, then goodbye | PASS |
| TC14 | Invalid play-again answer | `10`, `maybe`, `no` | "Please type 'yes' or 'no'." then goodbye | PASS |

**Additional checks:**
- 300 runs with the real (unpatched) `random` module and random mixed inputs (valid numbers, text, empty, decimals, out-of-range): 0 errors or tracebacks.
- Ctrl+C and end-of-input (EOF) both exit politely with no traceback.

## 9. How to Run on Windows

**Step 1 – Install Python (once).**
Download Python 3 from https://www.python.org/downloads/. During installation, tick **"Add Python to PATH"**, then click *Install Now*.

**Step 2 – Check the installation.** Open **Command Prompt** (press `Win + R`, type `cmd`, press Enter):

```
python --version
```

You should see something like `Python 3.x.x`. (If this fails, try `py --version`.)

**Step 3 – Go to the project folder.** Change the path to where you saved the folder:

```
cd C:\Users\YourName\Desktop\Cognifyz_Task_1
```

**Step 4 – Run the game.**

```
python number_guessing_game.py
```

If `python` is not recognized, use:

```
py number_guessing_game.py
```

**Step 5 – Play.** Type a number from 1 to 20 and press Enter. To quit at any time, press `Ctrl + C`.

**Screenshots:** After running the game, press `Win + Shift + S` to capture the Command Prompt window, and save the images in the `screenshots/` folder (for example `win_example.png` and `lose_example.png`).

## 10. Optional Web Version

`index.html` is a browser version of the same game (same rules, plus a clickable 1–20 board). It is an extra and is **not** part of the Python task requirements.

- Run locally: double-click `index.html`.
- Live demo: *add your Vercel link here after deploying*

## 11. Author

Prepared for the Cognifyz Technologies Software Development Internship, Task 1 – Level 1.
