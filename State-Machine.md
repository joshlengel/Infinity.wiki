# State Machine

As described in the Design page, the state machine is the heart of the game engine. Every piece of client code must be executed in a state. The structure of the state machine will be presented below:

<PRE>
_______________                          ______________     _____________
|             |                          |            |     |           |
| Start state |  ---- RequestExit() ---> | Next state | ... | End state |
|_____________|                          |____________|     |___________|
</PRE>

### OnStateEntered:

The client can save a reference to the previous state's resource by retrieving them from the StateEnteredEvent.

### OnStateUpdated:

The client can perform updating and input operations like camera movement and keyboard input.

### OnStateRendered:

The client can render the models in the state

### OnStateExited:

Caused by the main window closing or a call to RequestExit() in the previously mentioned functions, the client can add or remove any resources to or from the set received in the OnStateEntered function. Additionally, the client can specify which state should be transitioned to by calling Infinity::StateExitedEvent::SetNextState</*name of next state*/>().

***

Given the above structure the following is an example of some client code using the state system:

```C++

class StartState : Infinity::State
{
private:
    Infinity::Map<Infinity::String, Infinity::AnyResource> &m_resources;

    Infinity::Resource<Infinity::Model> m_model;

public:
    void OnStateEntered(Infinity::StateEnteredEvent &event)
    {
        m_model = Infinity::Model::CreateModel(1);

        // Initialize model
    }
    void OnStateUpdated(Infinity::StateUpdatedEvent &event) override;
    void OnStateRendered(Infinity::StateRenderedEvent &event) override;
    void OnStateExited(Infinity::StateExitedEvent &event) override;
}

```