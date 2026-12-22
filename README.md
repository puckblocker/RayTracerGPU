# RayTracerGPU

A GPU path tracer written in C++ and OpenGL 4.6 compute shaders, with a custom BVH, physically based materials and OBJ loading. Currently Windows only.

![Example Render: Cornell Box](100kCornell.png)

## Features

* **Custom BVH:** built on the CPU, flattened into a linear array and traversed on the GPU with a stack.
* **Progressive path tracing:** the image refines as samples accumulate.
* **Materials:** diffuse surfaces, dielectrics and conductors, with adjustable roughness.
* **Lighting:** point, directional and area lights, plus emissive spheres.
* **Camera effects:** depth of field, and motion blur for animated spheres.
* **Geometry:** spheres, planes, triangles and triangulated `.obj` meshes.
* **GUI:** load scenes, create new ones, pause rendering and save screenshots.

## How It Works

The BVH splits each box at the midpoint of its longest axis. If that leaves one side with less than a quarter of the triangles, it divides them into two equal halves instead, which limits the depth of the tree. The nodes are stored depth-first, so a left child always follows its parent and only the right child's index needs to be saved.

A compute shader traces each path through up to five surface hits, sampling the lights directly at each one.

## Getting Started

1. Download the latest `.zip` from the **Releases** tab and extract it.
2. Run the executable.
3. Under **Render**, enter a scene file name, click **Use Selected Scene**, then **Start**.

### Building from Source

Requires a GPU and driver that support OpenGL 4.6, plus GLFW, GLAD, GLM, Dear ImGui and stb_image_write.

Keep `renderer.comp` in the program's working directory, since it is loaded at startup.

## Using `.obj` Files

Meshes must be **triangulated**. To set up the camera and lights for a model, paste the settings from the `StandardScene` file at the top of the `.obj` file and adjust them.

## Known Issues

* Faces in the `v//vn` format do not load correctly.
* Layered materials render incorrectly.
* Emissive triangles are not sampled directly, so they produce noisy lighting on their own.
* The BVH does not account for object transforms, so transformed triangles may be missing from the render.
* Linux is not currently supported.

## Future Plans

* Texture mapping for imported models
* Tone mapping and exposure control
* Spectral rendering
* Light power (wattage) settings
* Volumetric rendering (fog and scattering)
* Animated sequences

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
