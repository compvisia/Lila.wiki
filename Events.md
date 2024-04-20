Events are used to make communicating with the program easier. The current event pattern being used is the [observer pattern](https://en.wikipedia.org/wiki/Observer_pattern), this means the event handler gets an event and handles it.

Events are included in the `Lila/Lila.h` header file, however some might be experimental and not included in the standard header file.

## Events

### Creating a custom event

Creating custom events are useful to have when something you added changes.
The events can even hold and preserve data.

```c++
class PEvent : public Lila::Event {
public:
    bool isEvent = true;
}
```

### Firing a event

You can fire a event when you want where ever you want.

```c++
...

PEvent pe;
Lila::EventBus::fireEvent(pe);

...
```

## Event handler

### Creating a custom event handler

The benefit of creating a custom event handler is you can detect certain events and not others.

```c++
class PEventHandler : public Lila::EventHandler {
    
    void onEvent(Lila::Event& e) override {
           ...
    }
}
```

### Adding a event handler

Event handlers must be added before use, if not then the handler will do nothing.

```c++
void run() override {
    ...

    PEventHandler pHandler;
    Lila::EventBus::addHandler(pHandler);

    ...
}
```

### Handling certain events

There are some different methods to handle certain events. This is in my opinion the best.
```c++
void onEvent(Lila::Event& e) override {
    // isInstanceOf is also included in Lila/Lila.h
    if(Lila::isInstanceOf<Lila::Event, PEvent>(&e)) {
        ...
    }
}
```