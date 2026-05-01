cmake_minimum_required(VERSION 3.21)

project(ClientServer)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED)

add_executable(myserver server.cpp)

target_link_libraries(myserver PRIVATE Boost::boost) 
