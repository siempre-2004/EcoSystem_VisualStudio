# AI Prairie

Watch a sheep head for a patch of grass. Now put a wolf in its way. The interesting part is when the sheep gives up on lunch.

[Watch the demo](https://drive.google.com/file/d/1k_PEsLRarymQPtNMKdQw2HAnTYpC7w7u/view?usp=sharing) · [Screenshots and state diagrams](https://siempre-2004.github.io/projects/ai-prairie.html)

![The simulation with debug paths visible](https://raw.githubusercontent.com/siempre-2004/siempre-2004.github.io/main/assets/projects/prairie-debug-original.webp)

## Follow one animal

Open [playground.sln](playground.sln) in Visual Studio 2022 with the C++ desktop tools. Choose **Debug / x64** and press F5. The project includes raylib under `vendor/`. If you run the executable separately, use `playground/` as the working directory for the textures.

Right-click an animal in view mode to inspect its state. Press **F2** to show paths. Left-click to move the herder. **F1** switches to the tile editor and back. The simulation stops advancing while you edit.

The state machines in [entity.cpp](playground/src/entity.cpp) decide when to eat, flee or hunt. [pathfinding.cpp](playground/src/pathfinding.cpp) handles A* routes. The two mode switches live in [appstate.cpp](playground/src/appstate.cpp).

## What if grass grew more slowly?

[Try it in a fork](https://github.com/siempre-2004/EcoSystem_VisualStudio/fork). In [entity.cpp](playground/src/entity.cpp), change `m_age += dt * 2.0f;` to `m_age += dt;` in the grass update. Rebuild and follow a sheep again. How far does it travel between meals?
