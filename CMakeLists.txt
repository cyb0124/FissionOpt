cmake_minimum_required(VERSION 3.14)
project(FissionOpt)
set(CMAKE_CXX_STANDARD 17)

add_library(FissionOpt STATIC
  Fission.h
  Fission.cpp
  OptFission.h
  OptFission.cpp
  FissionNet.h
  FissionNet.cpp
)

target_include_directories(FissionOpt PUBLIC
  ../xtensor/include
  ../xtl/include
)
