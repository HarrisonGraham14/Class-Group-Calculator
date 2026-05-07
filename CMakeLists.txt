cmake_minimum_required(VERSION 3.28)
project(cgcalc VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(cglib)

set_target_properties(cglib PROPERTIES LINKER_LANGUAGE CXX)

target_include_directories(cglib 
    PRIVATE 
        src
)

target_sources(cglib
    PRIVATE
        # src/
    
    PUBLIC
        FILE_SET publicHeaders
        TYPE HEADERS
        BASE_DIRS include
        FILES
            include/cglib/header.hpp
)

add_executable(cgcalc)

target_sources(cgcalc
    PRIVATE
        src/main.cpp
)

target_link_libraries(cgcalc
    PRIVATE
        cglib
)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

enable_testing()
add_subdirectory(tests)

message(STATUS "Makefile created successfully - ready to build.")