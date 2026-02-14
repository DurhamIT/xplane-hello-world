cmake_minimum_required(VERSION 3.15)
project(hello-xplane LANGUAGES C)

add_library(hello-xplane MODULE src/main.c)

target_compile_definitions(hello-xplane PRIVATE
    IBM=1
    XPLM200
    XPLM210
    XPLM300
    XPLM301
    XPLM303
    XPLM400
    XPLM411
)

target_include_directories(hello-xplane PRIVATE
    SDK/CHeaders/XPLM
    SDK/CHeaders/Widgets
)

target_link_libraries(hello-xplane PRIVATE
    ${CMAKE_SOURCE_DIR}/SDK/Libraries/Win/XPLM_64.lib
    ${CMAKE_SOURCE_DIR}/SDK/Libraries/Win/XPWidgets_64.lib
    opengl32
)

set_target_properties(hello-xplane PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
    OUTPUT_NAME hello-xplane
    SUFFIX .xpl
    PREFIX ""
)

# Remove per-configuration subdirectories (Debug/, Release/) that MSVC generators add
set_target_properties(hello-xplane PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY_DEBUG   ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
    LIBRARY_OUTPUT_DIRECTORY_RELEASE ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
    RUNTIME_OUTPUT_DIRECTORY_DEBUG   ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
    RUNTIME_OUTPUT_DIRECTORY_RELEASE ${CMAKE_SOURCE_DIR}/build/hello-xplane/win_x64
)
