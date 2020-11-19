Systems are covered in more detail in [the Entity Component System Tutorial](https://github.com/Terasology/TutorialEntitySystem).

We'll create a system called `TutorialSystem`, with the following header:

```java
@RegisterSystem(RegisterMode.AUTHORITY)
public class TutorialSystem extends BaseComponentSystem
```

We also need to add the following declaration within the class to allow for printing to the console:

```java
@In
private Console console;
```

First, we'll make a handler for our event. Event handlers are created by using the `@ReceiveEvent` annotation on a method:

```java
@ReceiveEvent(components={ConsoleComponent.class})
public void onConsole(ConsoleEvent event, EntityRef entity) {
    console.addMessage(event.getMessage());
}
```

Since the `ConsoleComponent` isn't used in this method (because it's just a marker component), we can add it to the `components` parameter of the annotation instead of adding it as a method parameter. Either way works; it doesn't make a difference in this case. The first parameter of the event handler is always the event we want to handle, which is our `ConsoleEvent` in this case. The second parameter is the entity receiving the event

First, we need something that sends out our event. For the sake of this tutorial, we'll use another event handler for `ActivateEvent`, which triggers when a player presses `E` on an entity, to call our event. We can also use this opportunity to demonstrate the 