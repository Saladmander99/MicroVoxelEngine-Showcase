# MicroVoxelEngine-Showcase
Proprietary high-performance C++/OpenGL micro-voxel engine. Engineered for extreme optimization featuring finite cellular automata physics, strict ECS architecture, and volumetric lighting. Achieves 60+ FPS on integrated graphics (8GB RAM) using AI-assisted data-oriented design.

https://youtu.be/fS3VVlx49ao?si=0R4RyZtYGK4TC60E   (Showcase)

Building an infinite, high-resolution micro-voxel world usually requires a high-end dedicated GPU. This project is a strict exercise in extreme optimization, memory management, and data-oriented design, running entirely on a standard laptop with integrated graphics.

By applying principles from my background in Automation and Industrial Control Engineering, and utilizing AI as an architectural co-pilot, I structured this C++/OpenGL engine to bypass traditional hardware bottlenecks.

Hardware Used for this Recording:

Processor: 12th Gen Intel Core i5-1235U (1.30 GHz)

RAM: 8GB

GPU: Intel UHD Graphics (Integrated)

Core Engine Features Shown:

Architecture: Custom Entity Component System (ECS) & Data-Oriented Design.

Rendering: 8x8x8 Micro-Voxel Grid, Greedy Meshing, and 3-Tier HLODs allowing a 24-chunk render distance.

Physics: Hybrid Cellular Automata handling finite fluid density and granular solid displacement (Sand, Gravel, Lava, Water) with AABB collisions.

Lighting: BFS Light Propagation, real-time RGB blending, and volumetric Godrays.

External Pipeline: All procedural assets (like the 18 tree with growth stages, 2d textures) are generated externally via custom lightweight software (TextureDesigner, TreeDesigner, CreatureDesigner) and loaded as text data—Zero PNGs.

I strongly advocate for the use of AI in software engineering. AI didn't "make a game for me", rather, it served as an advanced compiler of ideas. It allowed me to rapidly iterate complex C++ algorithms and mathematical logic that would normally take a solo developer years to optimize.
