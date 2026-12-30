# TerraForge

An open-source 2D sandbox action-adventure game and procedural tile-engine built in modern C++. Inspired by classic sandbox exploration games like *Terraria*, TerraForge focuses on high performance, mod-friendly architecture, and reusable C++20 engine components.

---

## Features (Planned & In Development)
* **Procedural World Generation:** Multi-layered 2D terrain, caves, biomes, and ore distribution using noise-based chunk generation.
* **High-Performance Tile Engine:** Chunk-based world streaming, dynamic 2D lighting, and destructible/placeable terrain.
* **2D Physics & Combat:** Custom AABB tile collision, player movement, crafting mechanics, and enemy AI.
* **Mod-Friendly Design:** Clean separation between core engine systems and gameplay data for easy community modding.

## Tech Stack
* **Language:** Modern C++ (C++20)
* **Build System:** CMake
* **Graphics & Windowing:** *(Add your library here — e.g., SDL2 / SFML / raylib)*

## Getting Started

### Prerequisites
* A C++20 compatible compiler (GCC, Clang, or MSVC)
* [CMake](https://cmake.org) (3.16 or higher)

### Building from Source
```bash
# Clone the repository
git clone https://github.com
cd TerraForge

# Configure and build
mkdir build && cd build
cmake ..
cmake --build .
