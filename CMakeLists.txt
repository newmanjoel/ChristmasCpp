
cmake_minimum_required(VERSION 3.11)
# Define the project name and enable the CXX (C++) language
project(ChristmasLightDriver)

# Specify the C++ standard to use (optional, but recommended)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src")
set(INCLUDE_DIR "${SRC_DIR}/include")

set(SOURCES 
	${SRC_DIR}/main.cpp
	${SRC_DIR}/ext_modules/rpi_ws281x/ws2811.c
	${SRC_DIR}/ext_modules/rpi_ws281x/rpihw.c
	${SRC_DIR}/ext_modules/rpi_ws281x/pcm.c
)




# Add an executable target named "hello_app" from the source file
add_executable(${PROJECT_NAME} ${SOURCES})

# Set the directories that should be included in the build command for this target
# when running g++ these will be included as -I/directory/path/
target_include_directories(${PROJECT_NAME}
    PRIVATE 
        ${PROJECT_SOURCE_DIR}/src/include
)

target_include_directories(${PROJECT_NAME}
    PRIVATE 
        ${PROJECT_SOURCE_DIR}/src/ext_modules
)