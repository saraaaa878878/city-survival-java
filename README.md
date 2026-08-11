# City Survival

A Java Swing survival game with tile-based movement, enemies, collectible food and weapons, inventory management, combat, save/load support, and a scrolling camera.

> Note: the original `map.txt` and image assets were lost. This restored version contains a newly created replacement map and replacement graphics so the project can run again. The Java gameplay source is based on the original project, with a small path fix in `InventoryPanel.java` so assets load from the project folder.

## Features
- Tile-based city map with camera scrolling
- Keyboard movement with arrow keys
- Randomly moving enemies and combat encounters
- Two weapon levels
- Three food/healing item types
- Inventory and HP display
- Save with **F5** and load with **F9**
- Restart and victory/game-over dialogs

## Controls
- **Arrow keys**: Move
- **1 / 2**: Equip weapons
- **3 / 4 / 5**: Use food items
- **F5**: Save game
- **F9**: Load game

## Project Structure
```text
city-survival-restored/
├── assets/
├── src/
│   └── citysurvival/
├── map.txt
├── README.md
└── .gitignore
```

## Compile and Run
Requires Java 17+.

From the project root:

```bash
mkdir -p out
javac -d out src/citysurvival/*.java
java -cp out citysurvival.Main
```

On Windows, the same commands work in Git Bash or a VS Code terminal with Java configured.
