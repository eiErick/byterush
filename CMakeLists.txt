cmake_minimum_required(VERSION 3.16)
project(byterushr CXX)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(ALL_SRC
  src/main.cpp
)

add_executable(${PROJECT_NAME} ${ALL_SRC})
target_include_directories(${PROJECT_NAME} PRIVATE include)
