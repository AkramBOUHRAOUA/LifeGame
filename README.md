# Conway's Game of Life – Java

A console implementation of **Conway's Game of Life**, the classic cellular automaton, in plain Java.

## Rules

On a square grid, each cell is alive (`▣`) or dead (`☐`). At each generation:

- a live cell with **2 or 3** live neighbours survives;
- a dead cell with exactly **3** live neighbours becomes alive;
- every other cell dies or stays dead.

## Code

| File | Role |
|---|---|
| `Board.java` | The grid. It counts the neighbours and computes the next generation in a separate buffer, so updates happen simultaneously. |
| `Position.java` | A cell's coordinates. |
| `App.java` | Places a **glider** on a 30×30 grid and prints 80 generations. |

## Run it

```bash
javac -d bin src/*.java
java -cp bin App
```
