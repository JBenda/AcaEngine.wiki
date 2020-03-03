AcaEngine notes

## requirements
* decent programming skills
   * preferably c++
* some linear algebra knowledge
   * matrices, vectors 
   * e.g. "Mathematik für Informatiker 2"  
* system with OpenGl 4.5 compatible GPU
  * \>= Nvidia GTX 400
  * \>= AMD Radeon HD 5000
  * \>= Intel® Iris® Plus Graphics 540 < 1000
  * \>= Intel® HD Graphics 500 < 1000
  * \>= Intel® UHD Graphics 620 < 1000

## dependencies
* meshes obj with custom loader
* textures ppm with custom loader
* scene as json use [library](https://github.com/nlohmann/json)
* glfw for window and input
* glew for opengl extensions
* glm for math
* [opengl lib](https://github.com/Thanduriel/wimp_s/tree/master/src/graphic/core)
* `C++17` + (`C++20` Concepts)
* docker

## topics
### motivation / scope
*0.5 weeks*
* Knowledge of the functional range and basic efficient implementation strategies
* experience in modern c++ and software engineering
* effective use of modern hardware (GPU,CPU)
* basis for exotic or lean games
* NOT a good basis if you just want to make games
  * will not cover all necessary components
  * many good and complete engines available (unity, unreal, ...)
* overview of required components: rendering, physics, sound, assets, ... 
### hello world with OpenGL
*2.5 weeks*
#### lecture  
* project setup: CMake, git, C++ build tools
  * for windows(msvc), linux(docker, editor of choice) 
* linear algebra refresh 
* shader pipeline
* OpenGL Shader (uniform, input layout)
* Vertex/Index-Buffer
* phong shading
#### task
* create simple Mesh class with transform
  * interface and obj loader is given 

### input
*1 week*
#### lecture
* logger usage
* glfw input handling
* usage json lib to load config
* abstraction key to action
* introduction HUD with label(font rendering)
#### task
* add clickable Button class to change the color of the cube
  * mouseover, mouse down states
  * function per call back
* load keybinding from config to pause rotation of the cube

### gameloop / object management
*4 weeks*
#### lecture
* [gameloop](https://gafferongames.com/post/fix_your_timestep/)
* handling gamestates
* array of objects / object of arrays (cache usage)
* entity component system
* lifetime management
* safe handles to entities (shared_ptr)
#### task
* integrate Mesh into component
* spawn/destroy multiple etities in scene

### physics
*1 weeks*
#### lecture
* movement, rotation (quaternions), angular velocity
* brute force collision detection (convex hull(Axis aligned bounding box))
* ~~inertia tensors, resolve collisions~~
#### task
* implement (angular) velocity, collision resolution

### shading
*1 week*
* shadow (mapping)
* ~~water~~
### scene management
*2 week*
* raycasts
  * already implemented?
* octrees
  * implementation with insert/delete is given
  * use Functor to access member
* culling
* accelerate collision detection
### post processing ?
* ambient occlusion
* glowing
### ~~dynamic objects~~
* ~~NPC/AI/behavior trees~~
* ~~Path finding~~
### outlook / possible custom tasks
* raytracing 
* batching
* release :name_badge: 
* procedural generation
* Level of detail
* preprocessing of assets
* fluid & gas simulation
    * ai support
* volume particle system
* solid body (breakable)
    
    


## preparation
* initial project with
    * libs as submodules
    * CMakeLists.txt
    * asset loaders
    * hello world window