# Osu Adventure: The Mask of Bad Luck

3D rhythm game written in C with raylib. Final project for a Computer Graphics course.

![Rhythm battle against the sorcerer](doc/capturas/combate.jpg)

A sorcerer curses a hero with a mask that cannot be removed and brings him bad luck. To break the spell, the hero crosses the castle, defeats an enemy on each level in rhythm battles and finally faces the sorcerer. The in-game text is in Spanish.

| 3D castle | Cutscene | Free mode |
| --- | --- | --- |
| ![Castle interior](doc/capturas/castillo.jpg) | ![Comic-style cutscene](doc/capturas/cinematica.jpg) | ![Free mode](doc/capturas/modo_libre.jpg) |

## Highlights

- **Graphics:** Blinn-Phong lighting with sun and torches, procedural textures and a knight animated with hierarchical transformations
- **Data structures:** a state stack for screens, a linked list for levels and a graph for the faces
- **Gameplay:** a story mode with cutscenes and a free mode that loads community maps
- **Companion web app:** the [`bda`](https://github.com/Jpi9525/Osu_adventure/tree/bda) branch adds accounts, roles and rankings with Python, Streamlit and MongoDB

The [final report](doc/DoctoFinalGC_JPSG.pdf) (in Spanish) explains the design in full.

## Requirements

- A C compiler (gcc; MinGW on Windows)
- [raylib 6](https://www.raylib.com/): included for Windows in `build/raylib`. On macOS or Linux, install it separately, for example with `brew install raylib`
- Optional: Python 3 and the `bda` branch, to play with an account

## Build and run

```
git clone -b graficacion https://github.com/Jpi9525/Osu_adventure.git
cd Osu_adventure
```

**Windows** (with MinGW gcc in the PATH):

```
build\build.bat
```

**macOS / Linux** (with raylib installed):

```
sh build/build.sh
```

## Controls

| Key | Action |
| --- | --- |
| Arrows or W/S, Enter, click | Move and select in menus |
| W A S D | Move the hero on the map |
| P | Pause and resume (map, battle and cutscene) |
| R | Restart the cutscene |
| Esc | Leave the cutscene or return to the menu |
| M (while paused) | Return to the main menu |
| Click, Z or X | Hit the notes in battles and free mode |
| Enter / Backspace / S | Tutorial: next / previous / skip |
| F5 (free mode) | Reload the `canciones/` folder |

## Repository structure

| Folder | Contents |
| --- | --- |
| `src/` | Source code (.c, .h) |
| `assets/` | Fonts, music, levels and rhythm charts |
| `doc/` | Final report, screenshots, architecture diagrams and work log |
| `build/` | Build scripts and raylib for Windows |
| `tools/` | `generar_canciones.py`: generates the music and charts |
| `ejemplo_partida.json` | Example of the JSON file the game exports after a match |

## Source files

| File | Purpose |
| --- | --- |
| `main.c` | Opens the window, loads everything and runs the main loop, updating and drawing the state on top of the stack |
| `juego.h` | Shared constants, structures, variables and functions |
| `pila_estados.c` | State stack (menu, map, battle, pause...) |
| `exploracion.c` | Map: hero movement, collisions, objects, the 3D castle and the HUD |
| `combate.c` | Story battles: music, sword attack, enemy attacks, portraits, winning and losing |
| `ritmo.c` | Notes, hit rating, score and accuracy, shared by battles and free mode |
| `pantallas.c` | Tutorial, results, pause, menu and name screen (account or guest) |
| `libre.c` | Free mode: song list, full-screen play and results |
| `cinematica.c` | Comic-style cutscenes (render to texture) |
| `nivel.c` | Reads levels from `.txt` into a linked list |
| `partitura.c` | Reads charts from `.txt` into an array of notes |
| `luz.c` | Lighting (sun, torches, Blinn-Phong) and lit objects |
| `caballero.c` | The hierarchical knight on the map |
| `rostro.c` | Faces as graphs (the hero's mask and the sorcerer's face) |
| `partida.c` | JSON file for each match |
| `cuenta.c` | Account login and match upload through the Python bridge |
| `texto.c` | Cinzel and MedievalSharp fonts |

## Playing with an account

Leave the password empty to play as a guest. Guest matches are saved only in `partidas/`. To sign in with an account from the web app, the game uses the `scripts/puente.py` bridge from the `bda` branch:

1. Copy `puente.ejemplo.txt` as `puente.txt` and set the path to your `bda` folder.
2. Make sure MongoDB is running.
3. When a match ends, the bridge uploads it to your account. If that fails, the JSON file stays in `partidas/` and you can upload it later from the web app.

## Free mode

1. In the web app, go to Mapas → Preparar descarga → Descargar .zip.
2. Unzip the file inside the game's `canciones/` folder. The zip already includes its own folder with `mapa.txt` and `cancion.ogg`.
3. In the game, open free mode, choose a song with the arrows and press Enter.

Click or press Z or X on each note when the ring reaches its edge. Missed notes cost health. With an account, the match is uploaded to the map's ranking.

## Credits

- **Fonts:** [Cinzel](https://fonts.google.com/specimen/Cinzel) (titles) and [MedievalSharp](https://fonts.google.com/specimen/MedievalSharp) (text), under the SIL Open Font License. The licenses are in `assets/fuentes/`.
- **Music:** generated with `tools/generar_canciones.py` from public-domain melodies by Beethoven, Grieg and Bach.
