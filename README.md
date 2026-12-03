
# Hangman Game in C

A simple, interactive, console-based **Hangman Game** developed using the C programming language. Players can guess hidden words from different categories, earn points, use hints, and compete through a leaderboard.

## Project Overview

This project implements the classic Hangman word-guessing game with a category-based question system. Players get a limited number of chances to guess each word correctly. The game also maintains a leaderboard to track and display player scores.

## Features

- **Player Name:** Enter your name before starting the game.
- **Multiple Categories:** Choose from four different categories:
  - Food
  - Sports
  - Animals
  - Movies
- **Hint System:** Get a hint after making your first incorrect guess.
- **Limited Chances:** Players get 5 chances to guess each word.
- **Scoring System:** Earn 5 points for each correctly guessed word.
- **Hangman Visualization:** Displays the hangman drawing according to incorrect guesses.
- **Leaderboard:** Displays player rankings based on total scores.
- **File Handling:** Saves leaderboard information in a text file.
- **Reset Leaderboard:** Clear existing leaderboard records.

## Technologies Used

- **Programming Language:** C
- **Compiler:** GCC
- **Concepts Used:**
  - Functions
  - Arrays and Strings
  - Structures
  - Conditional Statements
  - Loops
  - File Handling
  - User Input and Output

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Hangman.git
```

### 2. Navigate to the Project Directory

```bash
cd Hangman
```

### 3. Compile the Program

Using GCC:

```bash
gcc hangman.c -o hangman
```

### 4. Run the Game

On Windows:

```bash
hangman.exe
```

Or:

```bash
./hangman
```

## How to Play

1. Run the program.
2. Enter your player name.
3. Select **Start** from the main menu.
4. Choose one of the four available categories.
5. Guess the hidden word by entering individual letters or the complete word.
6. You have a maximum of 5 incorrect guesses.
7. Request a hint after your first incorrect guess.
8. Earn 5 points for every correctly guessed word.
9. Complete all five questions in the selected category.
10. View your score on the leaderboard.

## Project Structure

```text
Hangman/
│
├── hangman.c          # Main source code
├── leaderboard.txt   # Leaderboard data (generated at runtime)
└── README.md          # Project documentation
```

## Main Menu

The game provides four main options:

| Option | Description |
|--------|-------------|
| 1 | Start Game |
| 2 | View Leaderboard |
| 3 | Reset Leaderboard |
| 4 | Exit Game |

## Learning Outcomes

Through this project, we explored:

- Implementing game logic using C.
- Working with functions and modular programming.
- Managing strings and character inputs.
- Using structures to store player information.
- Implementing file handling for persistent leaderboard data.
- Developing an interactive console-based application.

## Author

**Your Name**

GitHub: [Your GitHub Profile](https://github.com/YOUR-USERNAME)

---

If you like this project, consider giving it a star!
