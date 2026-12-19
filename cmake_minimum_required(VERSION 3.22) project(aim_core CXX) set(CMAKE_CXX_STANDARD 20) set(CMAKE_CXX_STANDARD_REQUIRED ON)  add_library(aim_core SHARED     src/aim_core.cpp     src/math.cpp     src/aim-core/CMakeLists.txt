cmake_minimum_required(VERSION 3.22)
project(aim_core CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(aim_core SHARED
    src/aim_core.cpp
    src/math.cpp
    src/jni_bridge.cpp
)
target_include_directories(aim_core PUBLIC include)

if(ANDROID)
    target_compile_options(aim_core PRIVATE -fvisibility=hidden -O2 -Wall -Wextra)
    target_link_libraries(aim_core PRIVATE dl log)
else()
    add_executable(aim_test src/test_main.cpp)
    target_link_libraries(aim_test PRIVATE aim_core dl)
endif()
