## Screens managing
On application start **the first scene** with **UIScreenManager** component calls **ScreenAwake** method of main **ScreensManager** (singleton).

During this call initialization of **ScreensManager** occurs (global objects instantiation, screens stack initialization).

There are two main methods in **ScreensManager** - **PushScreen** and **PopScreen**

**SetScreen** method - replaces current screen with a new one in the screens stack.

**PushScreen** - loads a new screen (scene) and adds it to the screens stack.

**PopScreen** - loads a previous screen (scene) from the screens stack.

**ScreensManager** also manages arguments for the screens and screens background (check the demo for backgrounds examples).

## Panels managing
Main class for panels managing is **PanelsManager**. During initialization, it reads panels holders from a scene (if they are not provided) and inits them.

Main methods of **PanelsManager** are:
* GetPanel - returns a panel by name
* Show - displays a panel
* Close - hides a panel

**PanelsHolder** class is responsible for collecting panels from different sources, provides a panel to **PanelsManager** (by name), displays panels in the correct order in holders' "layer", display panels' background if required.

**PanelsHolder** component is used in scene hierarchy to divide UI into logical layers, set up panels sources (from a scene, by prefabs, from resources) and some shared options (for each logical panels layers).

## Panel
Every panel in a scene should have a **Panel** component (or custom component based on Panel).

It has several panel settings and Panel Properties list for simple panels (simple panels can use base Panel class).

For more complex panels custom component may be required.

## Main сlasses specification
### ScreensManager
It's a singleton for the entire app. This class manages screens stack (with screens' arguments) and global objects instantiation.

**PushScreen** - 
Puts screen to stack (and its' arguments) and loads a scene.

**PopScreen** - 
Gets screen from a stack (and its' arguments) and loads a scene. There is an option to reset already saved arguments or provide new arguments.

**CurrentScreenArguments** - 
Returns arguments of a current active scene.

### PanelsManager
It's a singleton for a scene or an entire app. If this component is not attached to any scene then must be inited on application start.

**GetPanel** - 
The main method of PanelsManager. There are several options to get panel object - by string name, by enum name, and by class name. On GetPanel call PanelsManager tries to find a panel in already inited panels list first. If it's new panel - PanelsManager asks PanelsHolders to find panel by name.

**Show** - 
Enables provided panel. During this call, InitPanel method of Panel component and OnPanelShow method of PanelsHolder are called.

_TODO: animations options here_

**Close** - 
Disables provided panel. During this call OnPanelClose method of PanelsHolder are called.

### PanelsHolder
There are several public properties to set up panels for panels holder in a scene. 

No public methods are required to call from app's custom code.