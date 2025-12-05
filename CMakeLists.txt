cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_OSX_ARCHITECTURES "x86_64")
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(CollabEdit VERSION 1.0.0)

# Solo i file funzionanti per ora
file(GLOB SOURCES
	src/main.cpp
	src/SupabaseClient.cpp
	src/LoginLayer.cpp
	src/SessionListLayer.cpp
	# src/CollabEditorLayer.cpp - commentato per ora
	# src/EditorHooks.cpp - commentato per ora
)

add_library(${PROJECT_NAME} SHARED ${SOURCES})

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
else()
    message(STATUS "Found Geode: $ENV{GEODE_SDK}")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

setup_geode_mod(${PROJECT_NAME})
target_include_directories(${PROJECT_NAME} PRIVATE src/)