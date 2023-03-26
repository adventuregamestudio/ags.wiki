The idea of a big refactor is as following: we theorize a number of components which the engine may be divided into, and then restructure the code into these components. For each component we try to define following:
 - its clear purpose and area of responsibility;
 - how would its interface and internal implementation would be separated; in other words, what would the component expose to the external users, and what keep private to itself;
 - clear and minimal dependencies on other components.
 
The division may be continued further by picking out parts of one bigger component into smaller ones.

I propose following basic structure:

    1. Engine, aka "mainframe".
        - Purpose: creates other parts and connects them together. Startups and shuts down the whole thing.
        - API: getting other component interfaces; general init and shutdown.
        - What's inside: 
        - Dependencies: System, Utils, Game engine, other components that it starts directly.

    2. System.
        - Purpose: provides interaction with the operating system.
        - API: A generic interface for anything that engine or utils might want from OS, which is not provided by a backend lib we're using (such as SDL2).
        - What's inside: OS-dependent implementation.
        - Dependencies: is ONLY allowed to depend on Utils.

    3. Utils.
        - Purpose: a collection of utility and helper functionality for anything common that does not have a direct connection to the engine and game logic. In other words, anything that may be used separately.
        - What's inside: data containers, streams, math, data processing, raw graphic manipulation, etc etc.
        - Dependencies: is ONLY allowed to depend on other parts from Utils, and System, if OS interaction is necessary.
    
    4. Game engine.
        - Purpose: complete game behavior.
        - API: start and shutdown the game; advance a logical frame. Wholesome API for issuing commands and changing properties of the game and its objects,
        that may be called by the engine itself or connected to a script interpretor.
        - What's inside: purely game logic, manipulates other things like graphics or audio using their respective APIs, but should not know or depend on anything about its exact surroundings (what OS, how it's presented on screen, and so on).
        - Dependencies: System, Utils, Graphics renderer, Media api, Filesystem api, else...
        
    5. Game utils.
        - Purpose: a collection of utilities related to game structures, but not relying on game logic.
        - What's inside: game data serialization, conversion, and similar.
        - Dependencies: only Utils.
    
    6. Script VM.
        - Purpose: runs scripts in a completely isolated enviroment.
        - API: start, interrupt, shutdown script execution. Allows to register "imports" (external functions from the engine or plugins).
        - What's inside: script bytecode execution.
        - Dependencies: only Utils.

    7. Graphics renderer.
        - Purpose: rendering a list of commands (texture objects & other effects) onto screen or another "surface".
        - API:
        - What's inside: performs render of textures and effects, taken from a list of commands, which is placed by the external code.
        - Dependencies: only Utils.
    
    8. Media subsystem.
        - Purpose: generic audio & video playback.
        - API:
        - What's inside: plays audio & video data placed inside by the external code.
        - Dependencies: only Utils.
    
    
        
Proposed directory structure:

    - system OR platform - handling system-specific operations
    - main OR engine - engine mainframe
    - script - script vm
    - game - game logic ; aka game engine; may have subdirs for various game parts: room, gui, etc
    - gfx OR graphics - renderers, maybe gfx utils too; only related to generic gfx operations, no game logic whatsoever
    - audio - audio subsystem; only related to generic sound playback, no game logic whatsoever
    - video - video subsystem; only related to generic video playback, no game logic whatsoever
    - util - various utilities

    NOTE: other utilities may have separate dirs here, e.g. "fonts" (but not game logic - that goes to game subdirs)
