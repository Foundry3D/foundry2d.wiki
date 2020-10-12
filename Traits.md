# Traits
Traits are the entry point into the engine events(awake, init,add,update). They are a way to write your gameplay code for your Foundry Objects. Objects can have an arbitrary amount of Traits that each have different behaviors. 

## Coming from Armory3d:
They are basically the same thing as the traits available in the armory game engine except for an new engine event which is Awake. It is called just before the onInit event.

## Coming from Unity:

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
They are programmed like haxe classe's except they extend the Trait class and add the different functions for each engine event in the new function of the class.
## Visual/LogicNode Traits
Visual Traits act like traits but are constructed visually in the Foundry 2d Editor. Here is an example from the editor:
![](https://github.com/foundry2D/foundry_wiki_images/blob/main/visual_traits/visualNodes.png)
