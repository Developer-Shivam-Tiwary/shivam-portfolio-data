# 🎯 Number Guessing Game | Java CLI Project

A simple **command-line Number Guessing Game built with Core Java**. The program picks a random 4-digit number between **1000 and 9999**, and the player has to guess it. It was built to practice problem-solving, logical thinking and programming fundamentals.

> Part of my **Practicing Problem-Solving & Logic Building** series, project #1.

---

## 📌 About the Project

Number guessing is a classic beginner exercise because it brings together the most important basics of programming in one small program: generating random values, taking user input, repeating actions in a loop and making decisions with conditions. This project turns those concepts into a working game.

---

## ✨ Features

- 🎯 Guess a randomly generated 4-digit number
- 🔢 Number range: 1000 to 9999
- 💡 Hint shown at the start of the game
- 💻 Simple command-line interface (CLI)
- 🧠 Good practice for logical thinking
- ⚡ Lightweight, written in Core Java with no external libraries

---

## 🛠️ Technologies & Concepts Used (and Why)

| Technology / Concept | Why I used it |
| -------------------- | ------------- |
| **Java (Core Java)** | A strongly typed, object-oriented language that is great for building solid programming fundamentals. |
| **Random number generation** | So the secret number is different every time the game is played, which makes the game replayable. |
| **`Scanner` class** | To read the player's guess from the keyboard at runtime. |
| **Loops** | To keep asking for guesses until the player finds the correct number. |
| **Conditional statements (`if-else`)** | To compare the guess with the secret number and decide what the program should do next. |
| **Separate classes (`Main`, `Check`)** | To keep the entry point and the game-checking logic separate, which is cleaner and easier to understand. |
| **JDoodle** | An online Java compiler, so anyone can run the game in the browser without installing Java. |

---

## 📸 Sample Output

```
************************************************
************* Number Guessing Game *************
************************************************
* Hint: There is a 4 digit number || HINT:- between 1000 to 9999
* Guess The number......
```

---

## 📁 Project Structure

```
java-number-guessing-game/
│
├── Main.java      # Entry point of the game
├── Check.java     # Guess-checking logic
├── img/           # Images used in the repository
└── README.md
```

---

## ⚙️ How to Run

### Option 1: Run Online

1. Open the [JDoodle project](https://www.jdoodle.com/ia/1WMf).
2. Click **Execute**.
3. Enter your guess when prompted.
4. Keep guessing until you find the number.

### Option 2: Run Locally

1. Install the **Java JDK** on your system.
2. Clone the repository:

```bash
git clone https://github.com/Developer-Shivam-Tiwary/java-number-guessing-game.git
cd java-number-guessing-game
```

3. Compile and run:

```bash
javac *.java
java Main
```

---

## 🎮 How the Game Works

```
Start game
   │
   ▼
Generate random number (1000–9999)
   │
   ▼
Ask player for a guess  ◄───────┐
   │                            │
   ▼                            │
Compare guess with secret ──► Wrong? try again
   │
   ▼
Correct! Game over 🎉
```

---

## 📚 Concepts Practiced

- Random number generation
- User input handling with `Scanner`
- Conditional statements (`if-else`)
- Loops and iterative logic
- Working with multiple classes in Java
- Basic problem-solving skills

---

## 🔮 Future Enhancements

- Higher / lower hints after each guess
- Track the number of attempts
- Difficulty levels
- "Play again" option

---

## 👨‍💻 Author

**Shivam Tiwary**
MCA Student | Java Programming | Aspiring Full Stack Developer

- GitHub: [Developer-Shivam-Tiwary](https://github.com/Developer-Shivam-Tiwary)

---

⭐ If you find this project useful, consider giving the repository a star!

*Part of my "Practicing Problem-Solving & Logic Building" series, #1*
