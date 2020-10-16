We'll go over this part quickly here, for more details see [the Entity Component System Tutorial](https://github.com/Terasology/TutorialEntitySystem).

Since modeling isn't the focus of this tutorial, we'll use the following assets copied from AdditionalRails:

* [materials/ConsoleEntity.mat](https://github.com/Terasology/TutorialEventsInteractions/blob/master/assets/materials/ConsoleEntity.mat)
* [mesh/ConsoleEntity.obj](https://github.com/Terasology/TutorialEventsInteractions/blob/master/assets/mesh/ConsoleEntity.obj)
* [mesh/bounds.obj](https://github.com/Terasology/TutorialEventsInteractions/blob/master/assets/mesh/bounds.obj)
* [textures/ConsoleEntity.png](https://github.com/Terasology/TutorialEventsInteractions/blob/master/assets/textures/ConsoleEntity.png)

First, we'll make a component called `ConsoleComponent` for our entity to use:

```java
public class ConsoleComponent implements Component {
}
```

Note that the class is completely empty. This might appear to make it useless, since it can't store any information; however, the only information we need to store in this case is whether or not the entity has the component. Empty components are often called "marker components" and are frequently used to "mark" entities so that they receive events tied to that component.

Now we'll make an entity called `ConsoleEntity`, containing the following data:

```json
{
    "Location": {
        "scale": 0.32
    },
    "Mesh": {
        "mesh": "TutorialEventsInteractions:ConsoleEntity",
        "material": "TutorialEventsInteractions:ConsoleEntity"
    },
    "HullShape": {
        "sourceMesh" : "TutorialEventsInteractions:bounds"
    },
    "RigidBody": {
        "mass": 250,
        "collisionGroup": "engine:world",
        "collidesWith": [
            "engine:world",
            "engine:debris",
            "engine:character",
            "engine:default"
        ]
    },
    "Trigger": {
        "detectGroups": [
            "engine:world",
            "engine:debris",
            "engine:sensor",
            "engine:kinematic",
            "engine:default"
        ]
    },
    "Console": {}
}
```

Most of this data is just for setting up the collision and modeling data; the main relevant part is the `"Console": {}` at the bottom which adds our `ConsoleComponent`. Since it's just a marker component, it doesn't have any data associated with it.