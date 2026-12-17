cmake_minimum_required(VERSION 3.20)
project(rt_video_detector LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(rtvd src/main.cpp)
target_compile_options(rtvd PRIVATE -Wall -Wextra -Wpedantic)

enable_testing()
add_test(NAME rtvd_runs COMMAND rtvd)
set_tests_properties(rtvd_runs PROPERTIES PASS_REGULAR_EXPRESSION "^rtvd ")
