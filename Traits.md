# Traits

## Table of Content:
- [Introduction](#introduction)
  - [Coming from Armory3d](#coming-from-armory3d)
  - [Coming from Unity](#coming-from-unity)
- [Trait Events](#trait-events)
- [Folder Organisation](#folder-organisation)

## Introduction
Foundry uses a trait(component) system to insert logic into Foundry Objects and make them interactive. They are the entry point into the engine events(awake, init,add,update).Objects can have an arbitrary amount of Traits that each have different behaviors. 

## Coming from Armory3d
They are basically the same thing as the traits available in the armory game engine except for a new engine event which is called Awake. It is called just before the onInit event which removes the need for `Scene.active.notifyOnInit()`. You should also look at the [Trait Events](#trait-events) as the event flow varies a bit from those in armory.

## Coming from Unity

They are the same thing as Monobehaviors except to have a function called by awake,update or init you need to do:
```
class MyScript extends found.Trait{
    public function new(){
        super();
        notifyOnInit(initFuntionName);
        notifyOnUpdate(updateFuntionName);
    }
}
```

## Code/Textual Traits
They are programmed like haxe classes except they extend the Trait class and add the different functions for each engine event in the new function of the class.

## Visual/LogicNode Traits
Visual Traits act like traits but are constructed visually in the Foundry 2d Editor. Here is an example from the editor:
![](https://github.com/foundry2D/foundry_wiki_images/blob/main/visual_traits/visualNodes.png)

## Trait Events

Trait exposes events - this makes it possible to get notified about the life-cycle of objects in a scene.

- `Trait.notifyOnAdd()` - gets called when an object is added to the scene(before or after the scene is ready)
- `Trait.notifyOnAwake()` - gets called just before Init when the scene is ready
- `Trait.notifyOnInit()` - gets called after Awake when the scene is ready
- `Trait.notifyOnRemove()` - object which this trait belongs to is removed from scene
- `Trait.notifyOnUpdate()` - update game logic here
- `Trait.notifyOnRender()` - update rendering here
- `Trait.notifyOnRender2D()` - update 2D rendering here

As the scene is being built asynchronously, `onAdd` event can get called at a time when not all scene objects are present yet. If trait construction depends on other scene objects, use `Trait.notifyOnAwake()` event which gets called as soon as the scene is fully constructed.

## Folder Organisation

