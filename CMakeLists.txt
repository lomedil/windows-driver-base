cmake_minimum_required(VERSION 3.26)
project(MyDriver LANGUAGES CXX)

# Definiciones para compilación en modo kernel
add_definitions(-D_KERNEL_MODE -DWIN32_LEAN_AND_MEAN -DUNICODE -D_UNICODE)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/FindWDK/cmake")
find_package(WDK REQUIRED)

if(NOT WDK_FOUND)
    message(FATAL_ERROR "You MUST have the Windows Driver Kit to build this CMake project! Install it at https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk#download-icon-step-3-install-wdk")
endif()

set(SOURCE_FILES src/driver.cpp)

# The base for CLion drivers.
# Uncomment to modify WDK_WINVER
# set(WDK_WINVER "0x0601") # 0x0601 is the default.
message(STATUS "The driver will be built for Winver " ${WDK_WINVER})

wdk_add_driver(${PROJECT_NAME}
    ${SOURCE_FILES})

target_link_libraries(${PROJECT_NAME} WDK::FLTMGR)