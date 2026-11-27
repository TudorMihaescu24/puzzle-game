# Puzzle Game

A JavaFX desktop app with two logic puzzles, Sudoku and Nonogram, each with an easy and a hard mode and a timer.

![Main menu, Sudoku and Nonogram screens](docs/screenshots/screens.png)

## How the puzzles are generated

Sudoku: the generator fills the three diagonal 3×3 boxes with shuffled digits, solves the rest of the board, then removes cells to make the puzzle. Hard mode removes more cells than easy mode.

Nonogram: the generator fills a random grid and then computes the row and column clues from it, so every puzzle has at least one solution.

## Tech

Java 21, JavaFX 21 (controls and FXML), Maven.

## Running it

```bash
./mvnw clean javafx:run
```

On Windows use `mvnw.cmd clean javafx:run`.

## Layout

```
src/main/java/com/example/sad/
  Menu.java, SceneController.java          main menu and navigation
  Sudoku.java, SudokuGame*.java            Sudoku generator and game screens
  Nonogram.java, NonogramGame*.java        Nonogram generator and game screens
  *DifficultySelector.java                 difficulty menus
src/main/resources/com/example/sad/*.fxml  screen layouts
```
