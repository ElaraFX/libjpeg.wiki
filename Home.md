## How to build LIBJPEG on Windows

- Open CMake to generate MSVC solution
- In CMAKE_CXX_FLAGS_RELEASE and CMAKE_C_FLAGS_RELEASE, replace all /MD with /MT
- In CMAKE_CXX_FLAGS_DEBUG and CMAKE_C_FLAGS_DEBUG, replace all /MDd with /MTd

Name|Value
---|---
LIBJPEG_BUILD_EXECUTABLES|OFF
LIBJPEG_BUILD_SHARED|OFF
