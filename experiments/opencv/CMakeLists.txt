cmake_minimum_required(VERSION 3.20)
project(test_opencv CXX)

# C++20
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenCV REQUIRED COMPONENTS core imgproc imgcodecs)
message(STATUS "OpenCV ${OpenCV_VERSION}")

add_executable(test_opencv main.cpp)
target_link_libraries(test_opencv PRIVATE ${OpenCV_LIBS})