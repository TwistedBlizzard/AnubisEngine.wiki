The Engine's job is to instantiate and update all the [Modules](Module). To instantiate the Engine, only a pointer to SDL_Window is required.

## Public Virtual Methods
### `~Engine()`
This is the destructor for Engine. It resets [m_objectManager](Engine#objectmanagerptr-m_objectmanager), [m_textureManager](Engine#texturemanagerptr-m_texturemanager), [m_renderer](Engine#rendererptr-m_renderer) and [m_timing](Engine#timingptr-m_timing) in that order and then calls `SDL_Quit()`
### `void Init()`
Calls `SDL_Init(SDL_INIT_EVERYTHING)` then the following methods in this order: [InitTiming](Engine#void-inittiming), [InitRenderer](Engine#void-initrenderer), [InitInputManager](Engine#void-initinputmanager), [InitEventManager](Engine#void-initeventmanager), [InitTextureManager](Engine#void-inittexturemanager), [InitObjectManager](Engine#void-initobjectmanager). [m_running](Engine#bool-m_running) is then set to `true`.
## Public Non-virtual Methods
### `Engine(SDL_Window* window)`
### `void Update()`
### `bool Running()`
Returns [m_running](Engine#bool-m_running).
## Protected Virtual Methods
### `void InitTiming()`
### `void InitRenderer()`
### `void InitEventManager()`
### `void InitInputManager()`
### `void InitObjectManager()`
### `void InitTextureManager()`
## Protected Member Variables
### `SDL_Window m_window`
### `bool m_running`
A boolean that tracks the running state of the engine. It can be set to false to stop the game loop.
### `InputPtr m_input`
A `shared_ptr` to [Input](Input) used for accessing hardware inputs from a [gamepad](Gamepad), [keyboard](Keyboard) or [mouse](Mouse). 
### `InputMapPtr m_inputMap`
### `TimingPtr m_timing`
### `RendererPtr m_renderer`
### `EventManagerPtr m_eventManager`
### `InputManagerPtr m_inputManager`
### `ObjectManagerPtr m_objectManager`
### `TextureManagerPtr m_textureManager`