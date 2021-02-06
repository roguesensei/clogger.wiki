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
To run unit tests, make sure you use the **CLOGGER_TEST** flag:
```shell
cmake -CLOGGER_TEST=ON ..
cmake --build .
```
Then run tests with `ctest`
```shell
ctest -C
```
