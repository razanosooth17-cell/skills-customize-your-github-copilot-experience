
# 📘 Assignment: Hangman Game Challenge

## 🎯 Objective

Build a classic Hangman game in Python to practice working with strings, loops, conditionals, lists, and user input.

## 📝 Tasks

### 🛠️ Word Selection and Setup

#### Description
Create a list of words and choose one randomly for the player to guess.

#### Requirements
Completed program should:

- Define a list of possible words inside the program.
- Use the `random` module to select one word at random.
- Store the selected word so it can be used by the game loop.

### 🛠️ Game Loop and Progress Display

#### Description
Implement the main game loop to accept letter guesses and show the players progress.

#### Requirements
Completed program should:

- Ask the player to guess one letter at a time.
- Display the current word progress with correctly guessed letters shown and unknown letters as underscores (e.g. `h _ n g m a n`).
- Track guessed letters and avoid counting the same wrong guess twice.

### 🛠️ Win/Lose Conditions and Messages

#### Description
Add end-of-game logic to detect whether the player wins or loses and show an appropriate message.

#### Requirements
Completed program should:

- Keep track of the number of incorrect guesses remaining.
- End the game when the player guesses all letters or runs out of attempts.
- Display a win message when the word is fully guessed.
- Display a loss message and reveal the correct word when attempts are exhausted.
