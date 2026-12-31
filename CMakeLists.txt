
cmake_minimum_required(VERSION 3.21)

project(RunInfoNoPercent)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK!")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

add_subdirectory(nodes)
add_subdirectory(run-info)
