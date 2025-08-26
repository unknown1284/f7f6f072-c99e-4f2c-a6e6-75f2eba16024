cmake_minimum_required(VERSION 3.16)
project(AndroidBinaryTranslator VERSION 1.0.0 LANGUAGES CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Set build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

# Compiler flags
set(CMAKE_CXX_FLAGS_DEBUG "-g -O0 -DDEBUG")
set(CMAKE_CXX_FLAGS_RELEASE "-O3 -DNDEBUG")

# Windows-specific settings
if(WIN32)
    add_compile_definitions(_WIN32_WINNT=0x0601)  # Windows 7
    add_compile_definitions(NOMINMAX)
    add_compile_definitions(WIN32_LEAN_AND_MEAN)
endif()

# Find packages
find_package(PkgConfig QUIET)

# Optional dependencies for production implementation
find_package(LLVM QUIET)
find_package(capstone QUIET)
find_package(ZLIB QUIET)

# Include directories
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# Main executable
add_executable(android_translator
    android_translator_prototype.cpp
)

# Link libraries
if(WIN32)
    target_link_libraries(android_translator
        kernel32
        user32
        advapi32
    )
endif()

# Optional library linking for production features
if(LLVM_FOUND)
    target_link_libraries(android_translator ${LLVM_LIBRARIES})
    target_include_directories(android_translator PRIVATE ${LLVM_INCLUDE_DIRS})
    target_compile_definitions(android_translator PRIVATE HAVE_LLVM)
endif()

if(capstone_FOUND)
    target_link_libraries(android_translator capstone::capstone)
    target_compile_definitions(android_translator PRIVATE HAVE_CAPSTONE)
endif()

if(ZLIB_FOUND)
    target_link_libraries(android_translator ZLIB::ZLIB)
    target_compile_definitions(android_translator PRIVATE HAVE_ZLIB)
endif()

# Installation
install(TARGETS android_translator
    RUNTIME DESTINATION bin
)

# Create example directory structure
install(DIRECTORY DESTINATION AndroidApps/system)
install(DIRECTORY DESTINATION AndroidApps/data/data)
install(DIRECTORY DESTINATION AndroidApps/sdcard)
install(DIRECTORY DESTINATION AndroidApps/cache)
install(DIRECTORY DESTINATION AndroidApps/vendor)

# Documentation
install(FILES android_binary_translator_design.md
    DESTINATION docs
)

# Print configuration summary
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ standard: ${CMAKE_CXX_STANDARD}")
if(LLVM_FOUND)
    message(STATUS "LLVM support: YES")
else()
    message(STATUS "LLVM support: NO (optional)")
endif()
if(capstone_FOUND)
    message(STATUS "Capstone support: YES")
else()
    message(STATUS "Capstone support: NO (optional)")
endif()
if(ZLIB_FOUND)
    message(STATUS "ZLIB support: YES")
else()
    message(STATUS "ZLIB support: NO (optional)")
endif()