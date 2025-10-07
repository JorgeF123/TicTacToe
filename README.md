# 🎮 TicTacToe v2 — Smarter AI Edition

A fully upgraded TicTacToe game built in Java where the user plays against a **computer powered by the Minimax algorithm**.  
This version improves on the original random-move logic by giving the AI the ability to think ahead, evaluate outcomes, and make *optimal decisions* every time.

---

## ✨ Features

- 🧠 **Smart AI:** Uses the Minimax algorithm to play perfectly — it never loses.  
- ⚙️ **Depth-based scoring:** Rewards faster wins and penalizes slower losses.  
- 💬 **Interactive console gameplay:** Simple user input and clean UI layout.  
- ✅ **Win detection:** Automatically detects wins, losses, and draws.  
- ♻️ **Replay logic:** Can handle full games and backtrack decisions efficiently.

---

## ▶️ How to Run

1. Make sure you have Java (JDK 8 or later) installed. Check with:  
   `java -version`  

2. Download or clone this repository:  
   `git clone https://github.com/JorgeF123/TicTacToe.git`  
   `cd TicTacToe`  

3. Compile the program:  
   `javac TicTacToe.java`  

4. Run the game:  
   `java TicTacToe`  

---

## 🧩 How the AI Works

The AI uses the **Minimax algorithm**, a recursive decision-making process from game theory.  
It simulates every possible future game state, scoring each outcome as:
- `+10` → AI (O) wins  
- `-10` → Player (X) wins  
- `0` → Draw  

Then, it backtracks through those possibilities to pick the move that maximizes its chance of winning — or forces a draw if victory isn’t possible.

---

## 📸 Example Output

![Gameplay Screenshot](https://raw.githubusercontent.com/JorgeF123/100-days-of-code/main/day10-19/outputs/day14_output.png)

---

## 🔗 Related

This project is an upgraded continuation of **[Day 14](https://github.com/JorgeF123/100-days-of-code)** from my `100 Days of Code` journey.

- 🕹️ **v1 Branch:** Random-move AI (original version)  
- 🤖 **v2 Branch:** Smarter AI using Minimax  

---

## 🏁 Version History

| Version | Description | Branch |
|----------|-------------|--------|
| v1 | Basic random computer moves | `main` |
| v2 | Minimax AI implementation | `v2` |

---

**Author:** [Jorge Flores](https://github.com/JorgeF123)  
🧠 *“Code. Learn. Repeat.”*
