# 1. 指定 CMake 最低版本（必须，避免语法兼容问题）
cmake_minimum_required(VERSION 3.10)

# 2. 项目名称（可选，但推荐，会定义 PROJECT_NAME 变量）
project(HelloCMake)

# 3. 生成可执行文件：第一个参数是可执行文件名，后续是源文件
add_executable(hello main.cpp)