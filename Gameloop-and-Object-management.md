## Gameloop and Object management

### slides
#### lecture 1
1. Gameloop
* frame times
 * responsive / smoothness feeling
 * tearing
 * fixed vs variable
* decoupling of physics / rendering ?
2. Gamestates
* combination of camera, inputs, scene logic
* menus, ingame, ...
#### task 1
* build main loop with state handling and frame time control

#### lecture 2
1. Entity Component Systems Overview
 * composition vs inheritance
 * memory layout and caches
 * possible approaches and trade offs
#### task 2
* build (efficient) ECS
  * API is given
  * does not need to work yet

#### lecture 3
1. Entity Component System Implementation
 * erase–remove idiom
 * slot maps
 * variadic templates

#### task 2.5
* complete ECS implementation
* integrate Mesh as MeshComponent

#### lecture 4
1. Lifetime management
 * mark destroyed, cleanup, register steps
 * safe references via shared pointers

#### task 3
* implement lifetime management
* create LifetimeComponent which destroys its Actor after a certain time
* build Scene where objects are spawned and die