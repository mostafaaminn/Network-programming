cmake_minimum_required(VERSION 3.21)

project(BoostBeastServer)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED)

add_executable(mybeast beast.cpp)

