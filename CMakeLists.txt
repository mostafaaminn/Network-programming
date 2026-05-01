cmake_minimum_required(VERSION 3.21)

project(ClientServer)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED)

add_executable(myserver server.cpp)
add_executable(myclient client.cpp)

target_link_libraries(myserver PRIVATE Boost::boost) 
target_link_libraries(myclient PRIVATE Boost::boost) 

