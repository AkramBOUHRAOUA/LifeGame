# Game of Life

Conway's Game of Life in plain Java, printed in the console.

![A glider crossing the grid](docs/glider.gif)

<sub>The 80 generations `App.java` prints, turned into a GIF.</sub>

Each cell on a square grid is either alive (`▣`) or dead (`☐`). At every generation, a live cell with two or three live neighbours survives, a dead cell with exactly three live neighbours comes alive, and every other cell dies or stays dead.

The code is three files:

- `Board.java` is the grid. It counts neighbours and builds the next generation in a separate buffer, so every cell changes at the same time.
- `Position.java` holds a cell's coordinates.
- `App.java` puts a glider on a 30 by 30 grid and prints 80 generations.

```bash
javac -d bin src/*.java
java -cp bin App
```
