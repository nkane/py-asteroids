# py-asteroids

A simple clone of the classic arcade game **Asteroids**, built with
[pygame](https://www.pygame.org/).

This project was built while following the
[Build Asteroids](https://www.boot.dev/courses/build-asteroids-python) course
on [Boot.dev](https://www.boot.dev/) — a guided, project-based path for learning
backend development and object-oriented programming in Python.

## Gameplay

Pilot a ship through a field of drifting asteroids and shoot them apart before
they hit you.

- Large asteroids split into two medium asteroids when shot.
- Medium asteroids split into two small asteroids.
- Small asteroids are destroyed outright.
- New fragments fly off at random angles and move faster than their parent.
- Colliding with any asteroid ends the game.

## Controls

| Key     | Action          |
| ------- | --------------- |
| `W`     | Thrust forward  |
| `S`     | Thrust backward |
| `A`     | Rotate left     |
| `D`     | Rotate right    |
| `Space` | Shoot           |

## Requirements

- Python >= 3.13
- [pygame](https://www.pygame.org/) 2.6.1 (declared in `pyproject.toml`)

This project uses [uv](https://github.com/astral-sh/uv) for dependency
management.

## Running

```bash
uv run main.py
```

Or, with pygame installed in your own environment:

```bash
python3 main.py
```

## Project structure

| File              | Responsibility                                      |
| ----------------- | --------------------------------------------------- |
| `main.py`         | Game loop, collision handling, sprite groups        |
| `circleshape.py`  | Base sprite class with position, velocity, collision|
| `player.py`       | Player ship — movement, rotation, shooting          |
| `asteroid.py`     | Asteroid — movement and splitting logic             |
| `asteroidfield.py`| Spawns asteroids at the screen edges over time      |
| `shot.py`         | Bullets fired by the player                          |
| `constants.py`    | Tunable game constants                              |

## Acknowledgements

Built as part of the **Build Asteroids** course on
[Boot.dev](https://www.boot.dev/).
