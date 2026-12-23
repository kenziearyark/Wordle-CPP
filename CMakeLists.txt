cmake_minimum_required(VERSION 3.16)
project(wordle_cpp LANGUAGES CXX)

find_package(CURL REQUIRED)
find_package(nlohmann_json 3.2.0 REQUIRED)

add_executable(wordle main.cpp)
target_compile_features(wordle PRIVATE cxx_std_17)
target_link_libraries(wordle PRIVATE CURL::libcurl nlohmann_json::nlohmann_json)
