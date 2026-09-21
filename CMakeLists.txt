# Check Installed Version
cmake_minimum_required(VERSION 3.22.1)
# Project Name
project(gpu_ray_tracer VERSION 1.0.0)

# Find Package
find_package(OpenGL REQUIRED)

set(IMGUI_DIR ${CMAKE_CURRENT_SOURCE_DIR}/dependencies/imgui)

# Build
add_executable(gpu_ray_tracer
    src/main.cpp
    src/package_manager.cpp
    src/viewport.cpp 
    src/glad.c
    src/bound_volume.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/imgui_impl_glfw.cpp
    ${IMGUI_DIR}/imgui_impl_opengl3.cpp)

# Located Header Files
target_include_directories(gpu_ray_tracer PRIVATE dependencies
                                                 ${IMGUI_DIR})
# Link Libraries
target_link_libraries(gpu_ray_tracer ${CMAKE_CURRENT_SOURCE_DIR}/glfw3.lib)

# Copy Test & Compute Shader File to Debug
# file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/scene.txt 
#           ${CMAKE_CURRENT_SOURCE_DIR}/src/renderer.comp
#      DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/Debug)

add_custom_command(TARGET gpu_ray_tracer POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    ${CMAKE_CURRENT_SOURCE_DIR}/scene.txt
    ${CMAKE_CURRENT_SOURCE_DIR}/src/renderer.comp
    $<TARGET_FILE_DIR:gpu_ray_tracer>
)