# Architecture — CS-330 Computer Graphics & Visualization

- **Interactive Slide Deck:** [View on Personal Site](https://uturuncuayaku.github.io/personal-gitpage-site/decks/computer-graphics.html)
- **Source:** `Final_Project/Source/` (`MainCode.cpp`, `SceneManager.cpp/.h`, `ViewManager.cpp/.h` — 1,430 LOC total)

## Module Dependency Map

```mermaid
graph TD
  Main["MainCode.cpp (175 LOC)"] --> View["ViewManager (311 LOC)"]
  Main --> Scene["SceneManager (944 LOC)"]
  Main --> Shader["ShaderManager"]
  View --> Shader
  View --> Camera["Camera + GLFW3 + GLM"]
  Scene --> Shader
  Scene --> Meshes["ShapeMeshes (5 shared primitives)"]
  Scene --> Stb["stb_image (7 textures)"]
```

## Initialization & Frame Loop

```mermaid
sequenceDiagram
  participant M as MainCode
  participant V as ViewManager
  participant S as SceneManager
  participant GL as OpenGL 4.6
  M->>V: CreateDisplayWindow(1000x800)
  M->>GL: InitializeGLEW() & LoadShaders()
  M->>S: PrepareScene() (Textures, Lights, Meshes)
  loop Every Frame
    M->>GL: glClear(COLOR | DEPTH)
    M->>V: PrepareSceneView() (WASD/Mouse + View/Proj)
    M->>S: RenderScene() (Desk, AirPods, MacBook, Clock, Dino)
    M->>V: glfwSwapBuffers() & glfwPollEvents()
  end
```
