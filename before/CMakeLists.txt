cmake_minimum_required(VERSION 3.17)
project(repro CXX)

include(FetchContent)
set(GODOTCPP_BUILD_PROFILE "${CMAKE_CURRENT_SOURCE_DIR}/../build_profile.json" CACHE PATH "" FORCE)
FetchContent_Declare(
    godot-cpp
    GIT_REPOSITORY https://github.com/godotengine/godot-cpp.git
    GIT_TAG godot-4.5-stable
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(godot-cpp)

add_library(my_ext SHARED ../a.cpp)
target_link_libraries(my_ext PRIVATE godot::cpp)
