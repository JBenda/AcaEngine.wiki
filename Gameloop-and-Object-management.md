## Gameloop and Object management

### slides
#### lecture 1
1. Gameloop
* frame times
 * smoothness feeling
 * tearing
 * fixed vs variable
* decoupling of physics / rendering ?
2. Gamestates
* combination of camera, inputs, scene logic
* menus, ingame, ...
#### task 0
* build main loop with state handling and frame time control

#### lecture 2
1. Entity Component Systems Overview
 * composition vs inheritance
 * memory layout and caches
 * possible approaches and trade offs

#### lecture 3
1. Entity Component System Implementation
 * erase–remove idiom
 * slot maps
 * variadic templates

#### lecture 4
1. Lifetime management
 * mark destroyed, cleanup, register steps
 * safe references via shared pointers