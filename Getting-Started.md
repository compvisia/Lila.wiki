Currently you need to modify the LilaEditor folder. This will change in the future

Navigate to `LilaEditor/src/EditorApp.cpp`

Here you will see the following file without all the comments.
```cpp
#define Entry            // This defines the entry point of the program.
#include "Lila/Lila.h"   // Includes the Lila Engine project.

#include "Editor/Editor.h" // Includes the Lila Editor project.

class EditorApp : public Lila::Application { // A custom application class to modify the behavior of the project.
public:
    // Public variables can go here

    EditorApp(Lila::ApplicationSpecs specs) { // Required constructor
        this->specs = specs;
        init();
    }

    void run() override { // This will be runned after the creation of this class
        // Code goes here

        // example code
        Lila::Renderer renderer;
        Lila::Mesh* mesh = renderer.newQueueMesh("PATH/TO/.obj");
        
        Lila::Keyboard keyboard;
        keyboard.setCallback(window->getWindow());

        glEnable(GL_DEPTH_TEST); // needs to be defined to render 3d objects correctly
        while(!window->windowClose()) {
            renderer.renderQueue();
            
            window->Update();
        }
    }

};

Lila::Application* Lila::CreateApp() { // Defined in Lila/core/Entry.h. It calls this to create a custom application
    Lila::ApplicationSpecs specs; // Struct for auto window creation (to disable set specs.headless to true), window size, app name.
    specs.name = "EditorApp";

    return new EditorApp(specs); // Returns a new custom application.
}
```

