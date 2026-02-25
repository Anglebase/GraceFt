# tests/CMakeLists.txt

include_directories(${GFt_INCLUDE_DIRS})

# Point.hpp TEST
add_executable(test_Point ${CMAKE_CURRENT_SOURCE_DIR}/Point.cpp)
# Size.hpp TEST
add_executable(test_Size ${CMAKE_CURRENT_SOURCE_DIR}/Size.cpp)
# Rect.hpp TEST
add_executable(test_Rect ${CMAKE_CURRENT_SOURCE_DIR}/Rect.cpp)
# Circle.hpp TEST
add_executable(test_Circle ${CMAKE_CURRENT_SOURCE_DIR}/Circle.cpp)
# Matrix.hpp TEST
add_executable(test_Matrix ${CMAKE_CURRENT_SOURCE_DIR}/Matrix.cpp)
# Signal.hpp TEST
add_executable(test_Signal ${CMAKE_CURRENT_SOURCE_DIR}/Signal.cpp)
# LMath.hpp TEST
add_executable(test_LMath ${CMAKE_CURRENT_SOURCE_DIR}/LMath.cpp)
# Line.hpp TEST
add_executable(test_Line ${CMAKE_CURRENT_SOURCE_DIR}/Line.cpp)
# Color.h TEST
add_executable(test_Color ${CMAKE_CURRENT_SOURCE_DIR}/Color.cpp)
target_link_libraries(test_Color ${PROJECT_NAME})
# Font.h TEST
add_executable(test_Font ${CMAKE_CURRENT_SOURCE_DIR}/Font.cpp)
target_link_libraries(test_Font ${PROJECT_NAME})
# BrushSet.h TEST
add_executable(test_BrushSet ${CMAKE_CURRENT_SOURCE_DIR}/BrushSet.cpp)
target_link_libraries(test_BrushSet ${PROJECT_NAME})
# TextSet.h TEST
add_executable(test_TextSet ${CMAKE_CURRENT_SOURCE_DIR}/TextSet.cpp)
target_link_libraries(test_TextSet ${PROJECT_NAME})
# Window.h TEST
add_executable(test_Window ${CMAKE_CURRENT_SOURCE_DIR}/Window.cpp)
target_link_libraries(test_Window ${PROJECT_NAME})
# Application.h TEST
add_executable(test_Application ${CMAKE_CURRENT_SOURCE_DIR}/Application.cpp)
target_link_libraries(test_Application ${PROJECT_NAME})
# Graphics.h TEST
add_executable(test_Graphics ${CMAKE_CURRENT_SOURCE_DIR}/Graphics.cpp)
target_link_libraries(test_Graphics ${PROJECT_NAME})
# Button.h TEST
add_executable(test_Button ${CMAKE_CURRENT_SOURCE_DIR}/Button.cpp)
target_link_libraries(test_Button ${PROJECT_NAME})
# UI.h TEST
add_executable(test_UI ${CMAKE_CURRENT_SOURCE_DIR}/UI.cpp)
target_link_libraries(test_UI ${PROJECT_NAME})
# RowLayout.h TEST
add_executable(test_RowLayout ${CMAKE_CURRENT_SOURCE_DIR}/RowLayout.cpp)
target_link_libraries(test_RowLayout ${PROJECT_NAME})
# ColumnLayout.h TEST
add_executable(test_ColumnLayout ${CMAKE_CURRENT_SOURCE_DIR}/ColumnLayout.cpp)
target_link_libraries(test_ColumnLayout ${PROJECT_NAME})
# GridLayout.h TEST
add_executable(test_GridLayout ${CMAKE_CURRENT_SOURCE_DIR}/GridLayout.cpp)
target_link_libraries(test_GridLayout ${PROJECT_NAME})
# Path.h TEST
add_executable(test_Path "${CMAKE_CURRENT_SOURCE_DIR}/Path.cpp")
target_link_libraries(test_Path ${PROJECT_NAME})
# Channel.hpp TEST
add_executable(test_Channel ${CMAKE_CURRENT_SOURCE_DIR}/Channel.cpp)
target_link_libraries(test_Channel ${PROJECT_NAME})
# MainWindow.h TEST
add_executable(test_MainWindow ${CMAKE_CURRENT_SOURCE_DIR}/MainWindow.cpp)
target_link_libraries(test_MainWindow ${PROJECT_NAME})
# Union TEST
add_executable(test_Union ${CMAKE_CURRENT_SOURCE_DIR}/Union.cpp)
target_link_libraries(test_Union ${PROJECT_NAME})
# Radio.h TEST
add_executable(test_Radio ${CMAKE_CURRENT_SOURCE_DIR}/Radio.cpp)
target_link_libraries(test_Radio ${PROJECT_NAME})
# UIRadio TEST
add_executable(test_UIRadio ${CMAKE_CURRENT_SOURCE_DIR}/UIRadio.cpp)
target_link_libraries(test_UIRadio ${PROJECT_NAME})
# Check.h TEST
add_executable(test_Check ${CMAKE_CURRENT_SOURCE_DIR}/Check.cpp)
target_link_libraries(test_Check ${PROJECT_NAME})
# UICheck TEST
add_executable(test_UICheck ${CMAKE_CURRENT_SOURCE_DIR}/UICheck.cpp)
target_link_libraries(test_UICheck ${PROJECT_NAME})
# Animation.hpp TEST
add_executable(test_Animation ${CMAKE_CURRENT_SOURCE_DIR}/Animation.cpp)
target_link_libraries(test_Animation ${PROJECT_NAME})
# json.hpp TEST
add_executable(test_json ${CMAKE_CURRENT_SOURCE_DIR}/json.cpp)
target_link_libraries(test_json ${PROJECT_NAME})
# Slider.h TEST
add_executable(test_Slider ${CMAKE_CURRENT_SOURCE_DIR}/Slider.cpp)
target_link_libraries(test_Slider ${PROJECT_NAME})
# UI_view TEST
add_executable(test_UI_view ${CMAKE_CURRENT_SOURCE_DIR}/UI_view.cpp)
target_link_libraries(test_UI_view ${PROJECT_NAME})
# ScrollBar.h TEST
add_executable(test_ScrollBar ${CMAKE_CURRENT_SOURCE_DIR}/ScrollBar.cpp)
target_link_libraries(test_ScrollBar ${PROJECT_NAME})
# TCP Net TEST
add_executable(test_TCP_SNet ${CMAKE_CURRENT_SOURCE_DIR}/net/tcp/server.cpp)
target_link_libraries(test_TCP_SNet ${PROJECT_NAME})
add_executable(test_TCP_CNet ${CMAKE_CURRENT_SOURCE_DIR}/net/tcp/client.cpp)
target_link_libraries(test_TCP_CNet ${PROJECT_NAME})
# UDP Net TEST
add_executable(test_UDP_SNet ${CMAKE_CURRENT_SOURCE_DIR}/net/udp/server.cpp)
target_link_libraries(test_UDP_SNet ${PROJECT_NAME})
add_executable(test_UDP_CNet ${CMAKE_CURRENT_SOURCE_DIR}/net/udp/client.cpp)
target_link_libraries(test_UDP_CNet ${PROJECT_NAME})
# InputBox.h TEST
add_executable(test_InputBox ${CMAKE_CURRENT_SOURCE_DIR}/InputBox.cpp)
target_link_libraries(test_InputBox ${PROJECT_NAME})