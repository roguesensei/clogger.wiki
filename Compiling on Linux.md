## Installation
### Ubuntu and debian-based distros
```shell
sudo apt update

sudo apt install build-essential cmake
```
### Arch Linux
```shell
sudo pacman -Sy

sudo pacman -S gcc cmake
```
## Building
```shell
mkdir build
cd build
cmake ..
cmake --build .
```