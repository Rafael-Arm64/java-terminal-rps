# Java Terminal Rock-Paper-Scissors

Simple Java console game of Rock-Paper-Scissors that tracks your wins, ties, and losses and prints the totals when you quit.

## Running it

You just need a JDK installed (`javac` and `java`).

```bash
git clone [https://github.com/Rafael-Arm64/java-terminal-rps.git](https://github.com/Rafael-Arm64/java-terminal-rps.git)
cd java-terminal-rps
javac RPS.java
java RPS
```

Type `rock`, `paper`, or `scissors` (not case-sensitive) when prompted, then enter `1` to play another round or `0` to quit and see your totals.

## Example output

```text
WELCOME TO MY GAME OF ROCK-PAPER-SICCORS! ENTER 0 TO QUIT AT ANYTIME
...
CHOOSE YOUR WEAPON: 
rock
COMPUTER CHOSE: SCISSORS... YOU WIN!
 
WOULD YOU LIKE TO CONTINUE?... ENTER 1 TO CONTINUE OR 0 TO QUIT
1
...
CHOOSE YOUR WEAPON: 
paper
COMPUTER CHOSE: PAPER... ITS A TIE!
 
WOULD YOU LIKE TO CONTINUE?... ENTER 1 TO CONTINUE OR 0 TO QUIT
0
YOU WON: 1 TIMES, TIED 1 TIMES & LOST 0 TIMES, WHAT A TRACK RECORD!
```

## Files

- `RPS.java`: game loop, random opponent pick, score tracking, and console output

## Known quirks

- `Math.random() * 4` can roll `0`, and the outcome checks only look for `1`, `2`, or `3` (so about 1 in 4 rounds skips the result and doesn't update the score).
- `userWeapon` isn't reset between rounds, so typing an invalid weapon after round 1 prints `INVALID WEAPON!` and then scores the round with your previous pick anyway.
- Typing `0` at the weapon prompt prints `INVALID WEAPON!` instead of quitting; `0` only exits at the continue/quit prompt.
- Any non-zero integer continues at the end-of-round prompt, and non-numbers crash `input.nextInt()` with `InputMismatchException`.
- Extra spaces around your weapon (like `"rock "`) count as invalid because input isn't trimmed.
