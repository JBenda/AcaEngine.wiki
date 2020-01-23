## hello world with opengl
[template](https://www.overleaf.com/5856215886jmjmzsdsjvsn)
*2-3 weeks*
### lecture  
* project setup: CMake, git, C++ build tools
  * for windows(msvc), linux(docker, editor of choice) 
* linear algebra refresh 
* shader pipeline
* OpenGL Shader (uniform, input layout)
* Vertex/Index-Buffer
* phong shading
### task
* create simple Mesh class with transform
  * interface and obj loader is given 

### notes
* git, cmake support only for commandline

### slides
#### lecture 1
1. motavation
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
    * homogenous coordinates
    * transformations
1. shader pipeline
    * coordinate systems, vertex shader
    * rasterization, fragment shader
    * glsl
    * uniforms
    * layout
    * vertexbuffer
1. first triangle
    * Effects: shaders, blendstate, drawing
    * phong shading
1. Obj loading
    * load cube and render
1. Textures (or in lecture 3)
    * load and bind 
    * texture coordinates
1. Reference slide
    * OpenGl tutorial
    * OpenGl documantation
    * GLEW docu
#### task 1
* create simple Mesh class with transform
  * interface and obj loader is given

