cmake_minimum_required(VERSION 3.21)
project(CXFreeBSDEmulator VERSION 0.1.0 LANGUAGES C)

include(CTest)
include("../CXEmulator/cmake/NativeFrontend.cmake")
cx_native_frontends(CXFreeBSDEmulator freebsd elf x86)
