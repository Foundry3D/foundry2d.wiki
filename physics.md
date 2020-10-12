# Physics

The physic engine used in Foundry is the [echo](https://github.com/AustinEast/echo/) physics library made by Austin East. The physics engine is updated before Traits update and after the awakes/inits of the scene. Objects which have a rigidbody added to their definition will automatically be setup right for use with this physics engine. Be sure to add a collider if ever you want collision detection:

![](https://github.com/foundry2D/foundry_wiki_images/blob/main/physics/inspector_rigibody.png)

When editing the collision you will use the collision editor which enables editing the collision to all collider types available in echo i.e. Circle Rectangle and Polygon colliders:

![](https://github.com/foundry2D/foundry_wiki_images/blob/main/physics/collision_editor_test.png)


With the power of macro's, we can know, based on a rigidbody, which object it is associated to by doing `body.object`. This will help when detecting collisions because the colliding bodies are returned to the listening function.

To add listeners use the onCollision function from the Objects class.