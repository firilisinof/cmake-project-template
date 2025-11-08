cmake_minimum_required(VERSION 3.20)

project(learncpp LANGUAGES CXX)

add_executable(main main.cpp)
target_compile_features(main PRIVATE cxx_std_17)
target_compile_options(main PRIVATE
    $<$<CONFIG:Debug>:-g -O0 -Wall -Wextra -Wpedantic -Werror>
    $<$<CONFIG:Release>:-O3>
)