# Design

Infinity uses a hidden entry point to abstract the game loop away. This entry point can be found in EntryPoint.h, but should be included as follows:

Make sure to include the entry point in a file which is **NOT** included by any other files (a .cpp file is a good choice).
To include the entry point, simply define INFINITY_ENTRY_POINT before include Infinity.h. This is all you need to get a functional entry point!

***

Currently the user has no control over the window. This is likely due to change. The client has control over the context (Not the creation or destruction) and any models and shaders that are created. All transactions are performed using an event system, so client code is more encapsulated.

There are four types of user-events:
Infinity::UserCreateEvent -> Sent once upon creation of the app, after the window and context have been initialized
Infinity::UserUpdateEvent -> Sent in a loop (speed varies depending on if vsync is enabled), only contains time delta
Infinity::UserRenderEvent -> Rendering should be done here, contains a handle the context
Infinity::UserDestroyEvent -> Sent once after the window was successfully closed, this is an ideal time to clean up resources

The client should only ever push following events:
Infinity::ApplicationExitedEvent -> Requests the application to close. This will still send an Infinity::UserDestroyEvent, so this is an ideal event for error-handling.

There exist many other useful events as well, described in the Events section.

The Infinity::Application class provides the user with some helper functions to make the capturing of these events easier.

Application::RequestExit() -> just pushes an Infinity::ApplicationExitedEvent behind the scenes.
Application::PushEvent(Event *event) -> pushes an arbitrary event 

***

To simplify the process of rendering rectangles onto the screen (Any kind of 2D rendering), the Renderer2D class has been created as a utility. This class only uses code available to the client and is therefore not necessarily more efficient than client code. Additionally, the client has access to a simple math library (without SIMD support, hard to maintain cross-platform) and a camera class (OrthoCamera, PerpectiveCamera to come soon).

***

Almost every polymorphic class/resource has the following structure:

``` C++
namespace Infinity
{
    class ResourceName
    {
    public:
        ResourceName(/* params on rare occasion */) {} // default constructor
        virtual ~ResourceName() {} // virtual default destructor

        virtual bool Init(/* params here */) = 0; // Init function returns true if successful, logs message otherwise
        virtual void Destroy() = 0; // Always successful, even if errors occurred previously

        static ResourceName *CreateResourceName(/* params for constructor */); // implemented in platform-specific code
    };
}
```

So following code will be very common in the client:

``` C++
void App::OnUserCreate(Infinity::UserCreateEvent *event)
{
    Model *model = Model::CreateModel();
   
    if (!model->Init())
    {
        INFINITY_CLIENT_ERROR("Error creating model");
        RequestExit();
        event->Consume();
        return;
    }
}

void App::OnUserDestroy(Infinity::UserDestroyEvent *event)
{
    model->Destroy();
    delete model;
}
```

***

That's it for the design page!