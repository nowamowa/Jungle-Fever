# Jungle Fever 

[![Language](https://img.shields.io/badge/language-C++-blue)](https://isocpp.org/) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Jungle Fever** is a terminal-based dungeon adventure game in **C++**, where players navigate a dungeon, fight NPCs, and collect treasure to escape Brandon.

---

## Features

- **Three Character Classes:** Each class has a unique **passive ability** influencing strategy.  
- **Random Events:** Encounter traps, treasure chests, and NPCs randomly, making every playthrough unique.  
- **Combat System:** Engage in **turn-based battles** requiring strategy and resource management.  
- **Save & Load:** Pause and resume gameplay at any time.  
- **Objective:** Collect the required treasure quota to escape the dungeon.

---

## Technical Highlights

- Object-oriented programming (**classes, inheritance, encapsulation**)  
- Randomized events and **dynamic gameplay**  
- Turn-based combat and **game state management**  
- **File I/O** for saving/loading progress  
- Conditional logic, loops, and **robust input validation**

---

## Installation & Compilation

```bash
# Clone the repository
git clone https://github.com/nowamowa/JungleFever.git

# Navigate to the project folder
cd JungleFever

# Compile using g++
g++ -o JungleFever main.cpp classes.cpp

# Run the game
./JungleFever
