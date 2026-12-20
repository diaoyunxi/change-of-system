cmake_minimum_required(VERSION 3.16)

project(change-of-system-tests
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

enable_testing()

# 两个测试文件各自带 main()，必须分别生成可执行目标；此前合并进
# cos_tests 一个 target 会在链接期报 "multiple definition of main"。
# 本文件由顶层 add_subdirectory(tests) 引入，CMAKE_SOURCE_DIR 是项目根，
# 因此 include 路径是 ${CMAKE_SOURCE_DIR}/src 而不是 ../src。
foreach(test_src test_event.cpp test_monitor_engine.cpp)
    get_filename_component(test_name ${test_src} NAME_WE)
    add_executable(${test_name} ${test_src})
    target_include_directories(${test_name} PRIVATE ${CMAKE_SOURCE_DIR}/src)
    target_link_libraries(${test_name} PRIVATE cos_core)
    add_test(NAME ${test_name} COMMAND ${test_name})
endforeach()
