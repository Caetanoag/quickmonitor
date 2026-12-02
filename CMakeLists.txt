cmake_minimum_required(VERSION 3.25)
project(quickmonitor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(quickmonitor src/main.cpp)
target_include_directories(quickmonitor PRIVATE include)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(quickmonitor PRIVATE -Wall -Wextra -Wpedantic)
endif()
