--------------------------------------------------------------------------
-- Common Definitions
--------------------------------------------------------------------------

**Game Data**: what defines a game.<br>
**Asset**: a distinct piece of Game Data.<br>
**Game Source**: an original game assets provided by user.<br>
**Game Package**: a final game form that can be run by the Engine. This is how game is supposed to be distributed.<br>
** **NB** **: Game Source and Game Package may be represented by same format or different ones.<br>
**Engine**: a program that loads and executes Game Data.<br>
**Runtime Data**: a game represented in the engine's memory.<br>
**Game Logic**: rules that determine how the engine uses game data and runs the game.<br>
**Build Tools**: non-visual (no GUI) programs that convert Game Project into the runnable Game Data.<br>
**Game Building**: a process of converting Game Source into Game Data. This involves using Build Tools.<br>
**IDE**: a visual program, with graphical user interface, that helps user work with the Game Source, run Game Building, and other operations.<br>


---------------------------------------------------------
-- Game and Data
---------------------------------------------------------

Game is built of Assets.<br>
Assets are: Entity definitions, Scripts and [Media] Resources.<br>
Entity is a dynamically created object that acts in game. Entities are described with Properties.<br>
Entities can be created, deleted, have their state changed, execute commands, provide feedback.<br>
Scripts are programs that are run by the engine as a custom part of Game Logic.<br>
Engine may provide default game program as an optional separate component. So do plugins.<br>
[Media] Resources provide means of representing the game and its entities, like visuals, audio, text, or else.<br>


---------------------------------------------------------
-- Entities and their behavior
---------------------------------------------------------

Entities are defined by their properties.<br>
Properties are universal and consistent, in the sense that a property may be addressed at design time or runtime, changed by the engine's built-in behavior, by loading and applying a data file, by script, by plugin.<br>

Entity has a game-wide unique ID that allows to reference it.<br>

All entities may be created, modified, saved, loaded or deleted anytime.<br>
Loading entities from game data should be no different from loading them from a game save, or instantiating them in script.<br>

The guideline for properties and behaviors is such that if the engine can implement certain entity behavior, then script or plugin could implement same behavior by using only exposed entity properties. This guarantees that there's no hidden mechanism in the game logic, and user may recreate and adjust any behavior.<br>
Default game logic may be implemented in the engine, but it may be likewise be implemented by user in a script or plugin.<br>
The game system should be organized so that it might be possible to have game logic purely in script, with engine only providing low-level functionality (rendering, IO, etc).<br>


---------------------------------------------------------
-- Scenes and entity relations
---------------------------------------------------------

Entities may have any number of children entities and one parent (if this entity is a child of another).<br>

The Scene is an abstract container, which begins with the root entity. That may be any kind of entity subtype. All the children of this root become part of the scene.<br>
It should be possible to create a new scene by extracting or cloning any children from this dependency tree and making topmost entity a new root.<br>

For example, in default implementation there may be a global root Scene called Game. Separate dynamically loaded and unloaded sub-Scenes could be called Rooms.<br>
Changing rooms work like unloading a sub-Scene of Game and loading another on its place.<br>

Besides defining a Scene, parent-child relation may have an impact on behavior of advanced entity subtypes.<br>
For example, for entities that define "position" in space, children's position will be applied relatively to their parent's.<br>
This means that if parent moves all children move along, and if child has a motion of its own then its produces a relative motion around parent.<br>


---------------------------------------------------------
-- Default entity hierarchy (DRAFT / EXAMPLE)
---------------------------------------------------------

* Entity: foundation of anything else<br>
    has ID<br>
    can be a part of a Scene, have parent and children<br>

TODO: how to support events and attach scripts to things?

* Thing (or Thing2D), inherits Entity<br>
    entity in 2D space<br>
    has transform (position, scale, rotation)<br>

* GraphicItem (SpriteItem, etc), inherits Thing<br>
    has a sprite (can be drawn upon too)<br>
    has all necessary advanced graphical properties (render layer reference, shader etc)<br>

* InteractiveItem (term?), inherits GraphicItem<br>
    has interaction mask/shape, which helps to determine when the entity is being clicked on<br>

TODO: how to support graphic z-layers?<br>
TODO: how to support individual render resolutions?<br>
TODO: how to support animations? E.g. Animation/Tween entity similar to AudioPlayback that is given a reference to GraphicItem it animates?<br>

* RoomObject, inherits InteractiveItem<br>
    has 2D collider, supports interacting with other RoomObjects and walkable areas<br>

* Character, inherits RoomObject<br>
    support advanced behavior: Walking, Speaking, etc<br>

* Area, inherits Thing<br>
    has size and shape<br>

* GUI, inherits InteractiveItem<br>

* AudioPlayback, inherits Entity<br>

* AudioEmitter, inherits Thing<br>
    defines position of an AudioPlayback in 2D space<br>

and so on

