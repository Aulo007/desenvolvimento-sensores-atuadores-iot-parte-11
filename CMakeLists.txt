# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.2.0-a4)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if(EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico_w CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(desenvolvimento-sensores-atuadores-iot-parte-11 C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(desenvolvimento-sensores-atuadores-iot-parte-11 desenvolvimento-sensores-atuadores-iot-parte-11.c)

pico_set_program_name(desenvolvimento-sensores-atuadores-iot-parte-11 "desenvolvimento-sensores-atuadores-iot-parte-11")
pico_set_program_version(desenvolvimento-sensores-atuadores-iot-parte-11 "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(desenvolvimento-sensores-atuadores-iot-parte-11 1)
pico_enable_stdio_usb(desenvolvimento-sensores-atuadores-iot-parte-11 0)

# Add the standard library to the build
target_link_libraries(desenvolvimento-sensores-atuadores-iot-parte-11
    pico_stdlib)

# Add the standard include files to the build
target_include_directories(desenvolvimento-sensores-atuadores-iot-parte-11 PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
)

# Add any user requested libraries
target_link_libraries(desenvolvimento-sensores-atuadores-iot-parte-11

)

pico_add_extra_outputs(desenvolvimento-sensores-atuadores-iot-parte-11)

