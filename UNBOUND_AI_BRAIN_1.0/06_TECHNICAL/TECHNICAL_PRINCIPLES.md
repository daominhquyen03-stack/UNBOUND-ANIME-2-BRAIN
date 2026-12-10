# Technical Principles

- Separate knowledge repository from game-source repository.
- Keep design decisions, implementation state, and test evidence distinct.
- Modular, maintainable architecture.
- Mobile/Android/browser performance is a priority.
- Stream/load worlds separately; avoid loading all 17 at once.
- Character gameplay should not depend on a specific 3D model implementation.
- Keep placeholders replaceable by future GLB/GLTF assets; convert FBX if needed.
- Do not claim cloud, login, multiplayer, or persistence is complete without backend implementation and verification.
- Keep credentials outside Git; use secure secrets management in deployment environments.
- Record source version/commit and test report for each meaningful release.
