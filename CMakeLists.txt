
cmake_minimum_required(VERSION 3.10)
project(WebcamCapture)

set(CMAKE_CXX_STANDARD 17)

# Include headers
include_directories(include)

# Find OpenCV
find_package(OpenCV REQUIRED)
include_directories(${OpenCV_INCLUDE_DIRS})

# Add source files
file(GLOB SOURCES "src/*.cpp")

add_executable(WebcamCapture ${SOURCES})
target_link_libraries(WebcamCapture ${OpenCV_LIBS})
