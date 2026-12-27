# Games Made Using Java

A Java desktop game repository featuring a classic **Brick Breaker** arcade game built with Java Swing and AWT.

## Tech Stack

- **Language:** Java (configured for **Java SE 21** in `.classpath` and `.settings/org.eclipse.jdt.core.prefs`)
- **UI & Graphics:** Java Swing & AWT (`java.desktop` module declared in `src/module-info.java`)
- **IDE Configuration:** Eclipse JDT project (`.project`, `.classpath`, `.settings/`)

## Project Structure

```text
Games-Made-Using-Java/
├── .classpath
├── .project
├── .settings/
│   ├── org.eclipse.core.resources.prefs
│   └── org.eclipse.jdt.core.prefs
├── bin/                                # Compiled .class files
│   ├── module-info.class
│   └── brickBreaker/
│       ├── GamePlay.class
│       ├── Main.class
│       └── MapGenerator.class
└── src/
    ├── module-info.java                # Declares module Brick_Breaker (requires java.desktop)
    └── brickBreaker/
        ├── Main.java                   # Entry point: creates the 700x600 JFrame window
        ├── GamePlay.java               # Game loop, rendering, physics, collisions, and input
        └── MapGenerator.java           # Generates and draws the 3x7 brick grid
```

## Included Game: Brick Breaker

The `brickBreaker` package implements a single-player Brick Breaker game:

- **Window:** Fixed `700 x 600` Swing `JFrame` titled `"Brick Breaker"` (`brickBreaker.Main`).
- **Gameplay:** A `3 x 7` grid (`21` bricks) rendered by `MapGenerator`, a paddle controlled by the player, and a bouncing ball driven by a Swing `Timer` (`10` ms delay).
- **Scoring & End States:** Destroying each brick awards `5` points. Clearing all `21` bricks displays `"You Won, Score: <score>"`, while letting the ball fall past the bottom (`y > 570`) displays `"Game Over, Score: <score>"`.

### Controls

- **Left / Right Arrow (`←` / `→`):** Move the paddle left or right (also starts play).
- **Enter:** Restart the game after winning or losing.

## Running the Project

### Prerequisites

- **JDK 21** (or compatible JDK with `java.desktop`)

### Option 1: Run from Eclipse

1. Open Eclipse and import the repository via **File > Import > Existing Projects into Workspace** (`.project` defines project `Brick_Breaker`).
2. Run `src/brickBreaker/Main.java` as a **Java Application**.

### Option 2: Compile and Run via Command Line

Run using the pre-compiled classes in `bin/`:

```bash
java --module-path bin --module Brick_Breaker/brickBreaker.Main
```

Or recompile from `src/` into `bin/` and run:

```bash
javac -d bin src/module-info.java src/brickBreaker/*.java
java --module-path bin --module Brick_Breaker/brickBreaker.Main
```
