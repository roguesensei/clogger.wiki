Assuming you have a project with a `lib` folder in your project root:
```shell
git submodule add https://github.com/RogueSensei/clogger lib/clogger
```
Example tree:
```
./
├─ lib/
│  ├─ clogger/
│  │  ├─ CMakeLists.txt
├─ src/
│  ├─ app.c
├─ CMakeLists.txt
```
Then inside your root `CMakeLists.txt` file:
```cmake
# Add clogger as a subdirectory
add_subdirectory("lib/clogger")
# Include clogger headers
include_directories("lib/clogger/src/")
include_directories("lib/clogger/include/")
# ...
# your build script...
# ...

# After you've built your own project, add it like you would a normal library
target_link_libraries(MyExecutable clogger)
```
Please refer to the official [CMake Tutorial](https://cmake.org/cmake/help/v3.19/guide/tutorial/index.html) for more information on building C/C++ projects with CMake.