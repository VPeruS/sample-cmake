cmake_minimum_required(VERSION 3.17)
project(repro CXX)

include(FetchContent)
set(GODOTCPP_API_VERSION "4.5" CACHE STRING "" FORCE)
set(GODOTCPP_BUILD_PROFILE "${CMAKE_CURRENT_SOURCE_DIR}/../build_profile.json" CACHE PATH "" FORCE)
FetchContent_Declare(
    godot-cpp
    URL https://github.com/godotengine/godot-cpp/archive/refs/pull/2099/head.tar.gz
)
FetchContent_MakeAvailable(godot-cpp)

add_library(my_ext SHARED ../a.cpp ../b.cpp)
target_link_libraries(my_ext PRIVATE godot::cpp)
