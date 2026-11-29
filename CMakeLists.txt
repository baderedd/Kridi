# 1. Minimum CMake version needed to read this file.
cmake_minimum_required(VERSION 3.20)

# 2. Name of the project, its version, and the language (C++ only).
project(kridi VERSION 0.1.0 LANGUAGES CXX)

# 3. Language rules: use C++17, refuse to compile if the compiler cannot,
#    and turn off compiler-specific extensions (so the code stays standard C++).
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 4. A switch you can turn on from the command line (OFF by default):
#    cmake -S . -B build -DKRIDI_SANITIZE=ON
option(KRIDI_SANITIZE "Build with AddressSanitizer and UBSan" OFF)

# 5. The program: an executable called "kridi", built from src/main.cpp.
add_executable(kridi src/main.cpp)

# 6. Warnings. PRIVATE means: only for building this target.
target_compile_options(kridi PRIVATE -Wall -Wextra -Wpedantic)

# 7. If the switch is ON, add the sanitizers. They must be given both
#    when compiling and when linking.
if(KRIDI_SANITIZE)
    target_compile_options(kridi PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer)
    target_link_options(kridi PRIVATE -fsanitize=address,undefined)
endif()