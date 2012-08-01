Dynamic objects are used when game entities have to be registered for being referable from script, and also to manage creation, serialization and deletion of dynamically created entities.

## Registering entities for script
When an engine variable has to be referenced directly from script, it is registered via `ccAddExternalSymbol()` function (similar to engine functions).

When the game entity requires extended handling, it is instead registered via `ccRegisterManagedObject()` function. In such cases when that is impossible or unwanted to allow script refer to the entity directly by address, a simple auxiliary struct is used, that holds entity's ID; that struct is registered in script system instead of entity object.

For example, for Character entities `CharacterInfo` objects are registered themselves.
Opposite to that, it is not always correct to reference `InventoryItemInfo` directly, since amount of inventory being held by character is not represented by instances of `InventoryItemInfo` class. Therefore objects of `ScriptInvItem` that hold inventory IDs are registered instead.

When the "object" function is called from the script, a pointer to registered object is passed as the first parameter (one may think of it as of 'this' pointer, although the usage of one is sometimes different).

## Dynamic objects
When the object is registered for script via `ccRegisterManagedObject()` function it is accompanied by a pointer to Dynamic Object. This object is used to further manage the registered script object.
The Dynamic Object can be of type, derived from class `ICCDynamicObject`, or, usually, of its direct descendant - class `AGSCCDynamicObject`.
A note should be made that script object and its managing object may be actually the same.

`ICCDynamicObject` is an abstract interface, which declares methods for:

1. `GetType()` for getting entity type;
2. `Dispose()` for disposing (safely destroy) the entity;
3. `Serialize()` for serializing the entity (writing its data to the stream).

`AGSCCDynamicObject` adds additional virtual function `Unserialize()` for reading serialized entity data back, and provides default implementations for disposing and serializing the entity.

In AGS there is a distinction between entities that are created when game runs (strings, dynamic sprites, overlays, opened files) and the entities which number is defined at game start and never changed (characters, room objects and hotspots, and so forth).
Therefore their management is different.

Dynamically created entities are represented by classes derived from `ICCDynamicObject`. When registered, these objects are used both as a script object and management object, in other words they manage themselves.
Examples are: `ScriptDateTime`, `ScriptDrawingSurface`, `ScriptDynamicSprite`.
When being disposed by memory management system these objects are deleted from memory.

Precreated entities (usually objects that are stored in static C arrays) are represented by their own related classes not derived from `ICCDynamicObject`. These classes have managing counterparts.
For example, class `CharacterInfo` is paired by `CCCharacter` class. `InventoryItemInfo` has an auxiliary struct `ScriptInvItem`, which is managed by `CCInventory` class.
When being disposed by memory management system these objects are not deleted from memory, they are rather deallocated during the engine deinitialization or when program is terminated.