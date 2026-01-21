cmake_minimum_required(VERSION 3.18)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

project(RayTracer)

# Include FetchContent module for downloading dependencies
include(FetchContent)

# Detect platform and set LibTorch URL
if(APPLE)
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "arm64")
    # Apple Silicon (M1/M2/M3/M4)
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cpu/libtorch-macos-arm64-2.10.0.zip")
  else()
    # Intel Mac - use CPU version (no separate x86_64 build for macOS)
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cpu/libtorch-macos-arm64-2.10.0.zip")
  endif()
elseif(UNIX)
  # Linux
  if(CMAKE_CUDA_COMPILER)
    # CUDA version (default to CUDA 12.6)
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cu126/libtorch-shared-with-deps-2.10.0%2Bcu126.zip")
  else()
    # CPU-only version
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cpu/libtorch-shared-with-deps-2.10.0%2Bcpu.zip")
  endif()
elseif(WIN32)
  # Windows
  if(CMAKE_CUDA_COMPILER)
    # CUDA version (default to CUDA 12.6)
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cu126/libtorch-win-shared-with-deps-2.10.0%2Bcu126.zip")
  else()
    # CPU-only version
    set(LIBTORCH_URL "https://download.pytorch.org/libtorch/cpu/libtorch-win-shared-with-deps-2.10.0%2Bcpu.zip")
  endif()
endif()

# Download and configure LibTorch
message(STATUS "Downloading LibTorch from ${LIBTORCH_URL}")
FetchContent_Declare(
  libtorch
  URL ${LIBTORCH_URL}
  DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)
FetchContent_MakeAvailable(libtorch)

# Set Torch directory
set(CMAKE_PREFIX_PATH ${libtorch_SOURCE_DIR})
find_package(Torch REQUIRED)

# Set C++ flags for PyTorch
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")

add_executable(miosRenderer main.cpp scene.cpp ppm.cpp)

find_library(OIDN_LIBRARY OpenImageDenoise HINTS /opt/homebrew/lib /usr/local/lib)
find_path(OIDN_INCLUDE_DIR OpenImageDenoise/oidn.hpp HINTS /opt/homebrew/include /usr/local/include)

if(NOT OIDN_LIBRARY)
  message(FATAL_ERROR "OpenImageDenoise library not found!")
endif()

if(NOT OIDN_INCLUDE_DIR)
  message(FATAL_ERROR "OpenImageDenoise include path not found!")
endif()

target_include_directories(miosRenderer PRIVATE ${OIDN_INCLUDE_DIR})
target_link_libraries(miosRenderer PRIVATE ${OIDN_LIBRARY} ${TORCH_LIBRARIES})

# Copy PyTorch DLLs to output directory on Windows
if(WIN32)
  file(GLOB TORCH_DLLS "${TORCH_INSTALL_PREFIX}/lib/*.dll")
  add_custom_command(TARGET miosRenderer
                     POST_BUILD
                     COMMAND ${CMAKE_COMMAND} -E copy_if_different
                     ${TORCH_DLLS}
                     $<TARGET_FILE_DIR:miosRenderer>)
endif()

