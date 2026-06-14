cmake_minimum_required(VERSION 4.2)
project(cbasics C)

set(CMAKE_C_STANDARD 17)

add_executable(cbasics
        main.c
)

target_compile_options(cbasics PRIVATE
        -Wall
        -Wextra
        -Wpedantic
)