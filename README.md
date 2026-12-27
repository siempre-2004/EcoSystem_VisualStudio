# AI Prairie

[Try the pathfinding demo in your browser](https://siempre-2004.github.io/projects/ai-prairie.html). Choose **Bring wolf closer** while the sheep is heading for grass. Watch where the new route starts.

[Watch the demo](https://drive.google.com/file/d/1k_PEsLRarymQPtNMKdQw2HAnTYpC7w7u/view?usp=sharing) · [State diagrams](https://siempre-2004.github.io/projects/ai-prairie.html#fsm)

![The simulation with debug paths visible](https://raw.githubusercontent.com/siempre-2004/siempre-2004.github.io/main/assets/projects/prairie-debug-original.webp)

## Follow one animal

Open [playground.sln](playground.sln) in Visual Studio 2022 with the C++ desktop tools. Choose **Debug / x64** and press F5. The project includes raylib under `vendor/`. If you run the executable separately, use `playground/` as the working directory for the textures.

Right-click an animal in view mode to inspect its state. Paths start visible. **F2** toggles the overlay, including the herder. Left-click to move the herder. **F1** switches to the tile editor and back. The simulation stops advancing while you edit.

The state machines in [entity.cpp](playground/src/entity.cpp) decide when to eat, flee or hunt. [pathfinding.cpp](playground/src/pathfinding.cpp) handles A* routes. The two mode switches live in [appstate.cpp](playground/src/appstate.cpp).

## What if the sheep started with more grass?

[Fork AI Prairie](https://github.com/siempre-2004/EcoSystem_VisualStudio/fork). In [world_init.cpp](playground/src/world_init.cpp), change `if (chance < 7)` to `if (chance < 30)`. Rebuild and compare the first few seconds of several runs. Look for how often two sheep head to the same patch.

That change only affects the initial meadow. To experiment with regrowth after a meal, look for `m_regrowTimer > 40.0f` in [entity.cpp](playground/src/entity.cpp).
