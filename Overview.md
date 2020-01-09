AcaEngine notes

**dependencies**
* meshes obj with custom loader
* textures ppm with custom loader
* scene as json use [library](https://github.com/nlohmann/json)
* glfw for window and input
* glew for opengl extensions
* glm for math
* [opengl lib](https://github.com/Thanduriel/wimp_s/tree/master/src/graphic/core)

* `C++17` + (`C++20` Concepts)
* docker

**topics**
* motivation / scope
    * everything :smiling_imp: 
* hello world with opengl (cube with transform) 
    * project setup 
    * linear algebra
    * shader pipeline
    * OpenGL Shader (uniform, input layout)
    * Vertex/Index-Buffer
    * phong shading
    * (2-3 weeks)
* input
    * absraction key to action
    * introduction GUI elements, usage
    * (1 week)
* gameloop / object management
    * array of objects / object of arrays
    * entity / component system
    * [gameloop](https://gafferongames.com/post/fix_your_timestep/)
* physics
    * bewegung / rotation (quaternion), angular velocity
    * collision detection (convex hull)
    * resolve collisions
* shading
    * shadow (mapping)
    * water
* scene management
    * raycasts
    * culling
    * octrees
* post processing
    * ambient occlusion
    * glowing
* dynamic objects
    * NPC/AI/behavior trees
    * Path finding
* outlook / review 
    * raytracing 
    * batching
    * release :name_badge: 
    * procedural generation



* features
    * level of detail
    * preprocessing of assets
    * fluid & gas simulation
        * ai support
    * volume particle system
    * solid bodys (breakable)
    
    


**preparation**
* initial project with
    * libs as submodules
    * CMakeLists.txt
    * asset loaders
    * hello world window