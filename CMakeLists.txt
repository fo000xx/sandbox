cmake_minimum_required(VERSION 3.31.7)

project(sandbox VERSION 0.0.1)
configure_file(${CMAKE_SOURCE_DIR}/src/version.h.in ${CMAKE_SOURCE_DIR}/src/version.h)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED True)

add_executable(Timetracker src/main.cpp)
