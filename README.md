# Class Group Calculator

This project is a Command Line Interface which allows calculations of class numbers, class groups, and factoring of integers using methods of computational algebraic number theory.


## Build Instructions

To build this project, you will need:
* **[CMake](https://cmake.org/download/)** (v3.28+)
* **C++20 Compiler** (GCC 13+, Clang 16+, or MSVC 19.30+)
* **[Ninja](https://github.com/ninja-build/ninja/releases)** (Default build tool)

Clone or download this repository, then run the following commands in a terminal inside the project folder:

```yaml
# Create and enter the build directory
mkdir build
cd build

# Configure the project
cmake ..

# Build the executable
cmake --build .

# Optional: install the executable to the system PATH
cmake --install .
```

An alternative to the final command is to manually add `build/bin` to your system PATH.


## Usage

Project usage instructions here