# 1.2.1
## Fixes
- chairs placed in water are now waterlogged instead of replacing the water
- dyeing a chair that is held up by a nearby wall no longer makes its leg reappear

# 1.2.0
## Fixes
- the chair models and hitboxes are no longer rebuilt on every collision check and every frame, which costs server tick time and FPS in rooms with many chairs
- the chairs are no longer drawn in the translucent render layer, which forced the chunk mesh to re-sort its faces every frame for no visual difference
- removed a duplicated water tick that was scheduled twice whenever a neighbouring block changed
