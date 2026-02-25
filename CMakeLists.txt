cmake_minimum_required(VERSION 3.22)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

project(GraceFt)

if(MSVC)
    add_compile_options(
        /source-charset:utf-8
        /std:c++20
        /MP
    )
endif()
add_definitions(-DUNICODE -D_UNICODE -D_USE_MATH_DEFINES)
set(CMAKE_CXX_STANDARD 20)                                # 设置c++版本

if(NOT ${CMAKE_BUILD_TYPE})
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# 引入EGE库
add_subdirectory(packages/xege)
set(EGE_INCLUDE_DIRS
    ${CMAKE_CURRENT_SOURCE_DIR}/packages/xege/include)    # 设置EGE头文件目录


set(GFt_INCLUDE_DIRS 
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/include/GraceFt)          # 设置头文件目录

# 构建GraceFt库
file(GLOB GFt_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp")
add_library(${PROJECT_NAME} STATIC)
target_sources(${PROJECT_NAME} PRIVATE ${GFt_SOURCES})
target_include_directories(${PROJECT_NAME} PRIVATE ${EGE_INCLUDE_DIRS})
target_include_directories(${PROJECT_NAME} PUBLIC ${GFt_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} xege ws2_32)
set_target_properties(${PROJECT_NAME} PROPERTIES
    CXX_STANDARD 20
    CXX_STANDARD_REQUIRED NO
)

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    add_subdirectory(tests)
endif()