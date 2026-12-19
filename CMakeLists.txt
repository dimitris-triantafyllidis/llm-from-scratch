cmake_minimum_required(VERSION 3.22)

project (
    Simulations
    VERSION 1.0
    LANGUAGES C CXX
)

include(cmake/features/Options.cmake)

set ( CMAKE_CXX_STANDARD           23 )
set ( CMAKE_CXX_STANDARD_REQUIRED  ON )
set ( CMAKE_CXX_EXTENSIONS        OFF )

include(FetchContent)

FetchContent_Declare (
    Array
    GIT_REPOSITORY https://github.com/dimitris-triantafyllidis/Array.git
    GIT_TAG main
)

FetchContent_MakeAvailable(Array)

# llm-from-scratch

add_executable ( llm-from-scratch
    ${CMAKE_CURRENT_SOURCE_DIR}/source/main.cpp
)

target_link_libraries ( llm-from-scratch
    PRIVATE
        Array::array
)

