# Game of Life in C++, driven from Python with pybind11

A small, worked example of the **pybind11** binding workflow: the core of Conway's Game of Life is a
C++17 class (`World`), compiled into a Python module (`cppdemo`) with pybind11 and CMake, and driven
from Python, where it is animated with matplotlib, exchanged with NumPy and timed against a
pure-Python version. Written as a teaching demo for people who have not used pybind11 before.

**[What is exposed](#what-python-sees) · [Build](#building-it) · [Run the examples](#running-the-examples) · [Patterns](#defining-a-pattern) · [Limitations](#limitations)**

## What Python sees

```python
import cppdemo

w = cppdemo.World(width=200, height=200)
w.randomize(alive_prob=0.3)
w.step()                       # one generation, computed in C++
state = w.get_state()          # numpy.ndarray of uint8, shape (height, width)
w.set_state(state)             # any 2D array of the right shape; non-zero means alive
w.set_cell(10, 5, 1); w.get_cell(10, 5)
```

`get_state` and `set_state` are the interesting part of `src/bindings.cpp`: they copy between the
C++ grid and a NumPy array with `py::array_t`, check the shape, and raise a Python exception if it
does not match.

## Building it

Requirements: Python 3 with `numpy` and `matplotlib`, CMake 3.15+, and a C++17 compiler (Visual
Studio 2022 on Windows, g++ or clang on Linux and macOS). CMake downloads pybind11 itself
(`FetchContent`, v2.12.0).

**Windows (Visual Studio):**

```bash
mkdir build
cd build
cmake -DPYTHON_EXECUTABLE="C:\path\to\python.exe" ..
cmake --build . --config Release
```

The module ends up at `build/Release/cppdemo.cp3XX-win_amd64.pyd`.

**Ubuntu / Linux:**

```bash
sudo apt install -y build-essential cmake python3 python3-dev python3-pip
python3 -m pip install numpy matplotlib

git clone https://github.com/bluefireF5ran/pybind_game_of_life.git
cd pybind_game_of_life
mkdir -p build && cd build
cmake -DPYTHON_EXECUTABLE=$(which python3) ..
cmake --build .
```

The module ends up at `build/cppdemo.cpython-XXX-x86_64-linux-gnu.so`. The example scripts find it
in `build/` or `build/Release/` on their own.

## Running the examples

From `examples/`:

```bash
python demo_patterns.py              # classic patterns (glider and others), animated with matplotlib
python demo_matplotlib.py            # a random 100 × 60 world, animated
python demo_two_ring_explosion.py    # the two-ring explosion pattern, animated
python spaceship_119P4H1V0.py        # the 119P4H1V0 spaceship, loaded from a text pattern and animated
python benchmark.py                  # 200 × 200 grid, 50 generations: pure Python vs C++
python test_numpy.py                 # NumPy round trip through get_state / set_state
python test_world.py                 # how a single state evolves, cell by cell
```

`benchmark.py` prints both times and the speed-up of the C++ `World` over a pure-Python loop on the
same random starting grid.

## Defining a pattern

Either as a list of live cells:

```python
def pattern_glider(w, x0, y0):
    """Place a glider with its corner at (x0, y0)."""
    for x, y in [(x0 + 1, y0), (x0 + 2, y0 + 1), (x0, y0 + 2), (x0 + 1, y0 + 2), (x0 + 2, y0 + 2)]:
        if 0 <= x < w.width and 0 <= y < w.height:
            w.set_cell(x, y, 1)
```

or as text, one row per line, `O` for a live cell (see `spaceship_119P4H1V0.py`):

```python
def place_world(world, x0, y0, pattern):
    for dy, row in enumerate(pattern):
        for dx, c in enumerate(row):
            if c == "O":
                world.set_cell(x0 + dx, y0 + dy, 1)
```

## Repository layout

```
src/
  world.hpp, world.cpp   the World class: grid, rules, step
  bindings.cpp           the pybind11 module (PYBIND11_MODULE), including the NumPy conversions
CMakeLists.txt           fetches pybind11 and builds the cppdemo module
examples/                the scripts above
```

## Limitations

- **A teaching example, not a fast Game of Life.** The benchmark compares the C++ class against a
  pure-Python double loop; a vectorised NumPy version would close much of that gap, and neither
  side uses bit-packing or parallelism.
- **pybind11 is pinned to v2.12.0**, which predates the newest Python releases; with a recent
  Python, bumping `GIT_TAG` in `CMakeLists.txt` may be needed.
- Code comments are in Spanish.
