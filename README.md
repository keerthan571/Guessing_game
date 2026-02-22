# 🎯 Number Guessing Game

A Java console-based interactive game where the program generates a random number between 1 and 100, and the user tries to guess it.

---

## 🚀 Features

- 🎲 Random number generation (1–100)
- 📉 Feedback if the guess is too high
- 📈 Feedback if the guess is too low
- 🔢 Displays total number of attempts
- 🔁 Continues until the correct number is guessed
- 🖥 Console-based user interaction

---

## 🛠 Technologies Used

- Java

## 📌 How It Works

1. The program generates a random number between 1 and 100.
2. The user enters a guess.
3. The program compares the guess with the generated number.
4. It displays:
   - "Too high! Try again."
   - "Too low! Try again."
5. The loop continues until the correct number is guessed.
6. The program displays the number of attempts taken.

---

## 📸 Sample Output
Guess a number between 1 and 100

Enter your guess: 55
Too high! Try again.

Enter your guess: 40
Too high! Try again.

Enter your guess: 20
Too low! Try again.

Enter your guess: 26
Too low! Try again.

Enter your guess: 30
Too high! Try again.

Enter your guess: 27
Congratulations! You guessed correctly.
Number of attempts: 6

---

## 🧠 Concepts Used

- Random Class (`java.util.Random`)
- Scanner Class (`java.util.Scanner`)
- While Loop
- Conditional Statements (if-else)
- Counter variable for tracking attempts

---

## 📈 Complexity

- **Time Complexity:** O(n)  
  (Depends on the number of guesses made by the user)

- **Space Complexity:** O(1)  
  (Uses a constant amount of memory)

---

## 👨‍💻 Author

Keerthan Poojari
