# 1. 基础配置
cmake_minimum_required(VERSION 3.15)  # 建议使用较新版本以获得更好功能支持
project(ShapeBasedMatching LANGUAGES CXX)  # 明确指定项目名称和语言

# 2. 构建类型设置 (Debug/Release)
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Choose build type: Debug Release RelWithDebInfo MinSizeRel" FORCE)
endif()

# 3. C++标准配置
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)  # 禁用编译器特定扩展，提高可移植性

# 4. 编译器特定标志配置
if(MSVC)
    # MSVC 编译器设置
    add_compile_options("/W3")  # 警告等级3
    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        add_compile_options("/Od")  # 禁用优化
    else()
        add_compile_options("/O2")   # 优化级别2
    endif()
else()
    # GCC/Clang 编译器设置
    add_compile_options("-Wall" "-Wextra")
    
    # 平台特定优化
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "arm")
        add_compile_options("-mfpu=neon")
    else()
        add_compile_options("-march=native")
    endif()
    
    # 调试/发布模式设置
    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        add_compile_options("-O0" "-g3" "-ggdb")
    else()
        add_compile_options("-O3")
    endif()
endif()

# 5. 查找依赖包
# 灵活查找OpenCV - 解决版本兼容性问题
find_package(OpenCV QUIET)
if(NOT OpenCV_FOUND)
    find_package(OpenCV 4 QUIET)  # 先尝试4.x版本
endif()
if(NOT OpenCV_FOUND)
    find_package(OpenCV 3 REQUIRED)  # 再尝试3.x版本
endif()

# 6. 包含目录设置
include_directories(
    ${OpenCV_INCLUDE_DIRS}
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/MIPP
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)


# 8. 创建可执行文件
add_executable(${PROJECT_NAME}_test 
    line2Dup.cpp test.cpp
)

# 9. 链接库
target_link_libraries(${PROJECT_NAME}_test ${OpenCV_LIBS})

# 10. 目标特定属性设置
target_compile_features(${PROJECT_NAME}_test PRIVATE cxx_std_14)

# 针对不同编译器设置特定选项
if(MSVC)
    target_compile_options(${PROJECT_NAME}_test PRIVATE 
        $<$<CONFIG:Debug>:/Od>
        $<$<CONFIG:Release>:/O2>
    )
else()
    target_compile_options(${PROJECT_NAME}_test PRIVATE 
        $<$<CONFIG:Debug>:-O0 -g3>
        $<$<CONFIG:Release>:-O3>
        # 移除了可能导致MSVC错误的-Wno-sign-compare标志
    )
endif()

# 11. 安装规则（可选）
install(TARGETS ${PROJECT_NAME}_test
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)

# 12. 配置总结信息
message(STATUS "===============================================")
message(STATUS "项目配置摘要:")
message(STATUS "  项目名称: ${PROJECT_NAME}")
message(STATUS "  构建类型: ${CMAKE_BUILD_TYPE}")
message(STATUS "  C++ 标准: ${CMAKE_CXX_STANDARD}")
message(STATUS "  编译器: ${CMAKE_CXX_COMPILER_ID}")
message(STATUS "  OpenCV 版本: ${OpenCV_VERSION}")
message(STATUS "This is a status message")
message(STATUS "===============================================")