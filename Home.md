Welcome to the opengl-voxel-engine wiki!

# TODO
---
### Optimizations
- [ ] Optimize GPU memory usage:
  - [ ] Implement greedy meshing:
    - ⚠️ MIGHT NEED TO REIMPLEMENT BUFFER DATA FLOW.
  - [ ] Implement a way to remove redundant faces:
    - If a voxel is removed or placed, we might have to recalculate vertex data, however, very memory efficient.
- [ ] Optimize noise generation.

### World Generation
- [ ] Implement procedural generation:
  - [ ] Cache loaded chunks - most likely with generic map data structure.

### Player Model
- [ ] Implement player collision:
  - [ ] Implement AABB collision.
- [ ] Implement basic player movement:
  - [ ] Horizontal strafing.
  - [ ] Jumping.