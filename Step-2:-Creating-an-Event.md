This process is covered in more detail in [[Creating Events]].

We'll create a class called `ConsoleEvent` for this event, with the following contents:

```java
public class ConsoleEvent implements Event {
    private String message;

    public ConsoleEvent(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}
```

Other than the `implements Event`, you'll notice that this class is just a regular Java class. It consists only of a private `String` variable, a constructor, and an accessor. This doesn't seem like much more than an immutable container for a `String`, and as far as we're concerned, it really isn't. An event is more or less just a regular Java object which is passed to a system which can handle it.