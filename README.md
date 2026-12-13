This is just az experiment , this isnt meant to be the final Fluxion engine , the proper engine is https://github.com/kisstp2006/fluxion-engine
# Fluxion C3 Engine

The engine sources are grouped by responsibility. All implementation here is Fluxion's own; the ezEngine tree is a structural reference only.

## Layout

- `Code/Engine/Core` — application entry point and engine foundations.
- `Code/Engine/Animation` — animation runtime.
- `Code/Engine/RendererCore/Renderer2D` and `Renderer3D` — rendering modules.
- `Code/EnginePlugins` — optional engine features such as audio, importing, physics, scripting, navigation and UI.
- `Code/Tools` — build-time and developer tools.
- `Code/Samples` — runnable examples.
- `Data/Base/Shaders` — shared engine shaders, separated by rendering module.
- `Code/UnitTests` — tests grouped by engine area.
- `Documentation` and `Utilities` — project documentation and helper scripts.
- `lib` — C3 library search path; `build` — generated output.

The current executable starts in `Code/Engine/Core/Application/main.c3`. External C3 API sources are listed in `project.json` and stay in their separate sibling repositories under `deps/`.
