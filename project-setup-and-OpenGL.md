## hello world with opengl
### notes
* git, cmake support only for commandline

### slides
#### lecture 1
1. motivation
    * what is a game engine
    * parts which will be explored
1. git fork workflow
    * fork
    * changes
    * master rebase
    * pull-request (small mention)
    * submodules
1. C++ build tool
    * C++ model: header, source, linking
    * CMake usage
    * the CMakeLists.txt: find_package, target_link_libraries, add_executable
1. Reference slide
    * CMake doc
    * git doc
#### task 0
* make sure that the project builds and runs :heavy_exclamation_mark:
#### lecture 2
1. linear algebra
    * vectors, matrices
    * homogeneous coordinates
    * affine transformations
1. shader pipeline
    * coordinate systems, vertex shader
    * rasterization, fragment shader
    * glsl
    * uniforms
    * layout
    * vertexbuffer
1. first triangle
    * Effects: shaders, blendstate?, drawing
1. Obj loading
    * load cube and render
1. Reference slide
    * OpenGl intro tutorial
    * OpenGl documentation
    * GLEW docu
#### task 1
* create simple Mesh class with transform
  * interface and obj loader is given
#### lecture 3
1. Camera
1. phong shading
    * transforming normals
1. Textures
    * load and bind
    * texture coordinates
#### task 1
* add shading, textures
* create Camera class

