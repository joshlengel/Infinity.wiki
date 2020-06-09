# Events

Infinity uses an event system to notify the client and other backend components about state changes.

Here are all of the events:

***
WindowResized, WindowClosed -> No information, only sent by window
***
ApplicationExited -> No information, can be sent by user, a UserDestroyEvent will follow if no exceptions occur
***
UserCreate, UserDestroy -> No information, should be caught by client
***
UserUpdate -> Time delta information, should be caught by client (Do not perform any rendering in response, only updating)
***
UserRender -> Context information, should be caught by client (This is where rendering should be performed)
***
KeyPressed, KeyReleased -> key information, can be caught by client
***
MousePressed, MouseReleased -> Button information, can be caught by client
***
CursorEntered, CursorExited -> Sent when cursor enters or exits the window, no information, can be caught by client
***
CursorMoved -> Cursor position information, can be caught by client
***

Infinity::Application has an event queue to which these events can be pushed. It also contains a set of event-listeners, which are just callback functions taking an Infinity::Event* as an argument and returning void. The following pseudo-code explains the way events are handled:

```
void DispatchEvents():
    for (event : events):
        for (listener : listeners):
            listener.catch(event)
            if (event.isconsumed()) break out of listener loop

        events.pop(event)

void main():
    Initialize window and context

    events.push(UserCreateEvent)

    DispatchEvents()

    while (!window.shouldclose()):
        Update window and swap buffers

        events.push(UserUpdateEvent(deltatime))
        events.push(UserRenderEvent(context))

        DispatchEvents()

    events.push(UserDestroyEvent)

    DispatchEvents()
```

***

All events contain a pointer to the object that called them (or takes ownership of them). This information can be used to access information about the caller (assuming the caller is known statically). The following code shows an example of this:

``` C++
void CallbackFunction(Infinity::Event *event)
{
    if (event->GetType() == Infinity::Event::EventType::WindowClosedEvent)
    {
        Infinity::Window *window = static_cast<Infinity::Window*>(event->GetCaller());
        // Now you have a handle to the window!
    }
}
```