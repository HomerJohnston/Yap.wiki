This page offers generic high-level instructions on how to make Yap work in your project.

&nbsp;

---
### Prerequisites
- Unreal 5.4 or later.
- Gameplay Tags enabled in your project.
- FlowGraph plugin installed and enabled in your project.

&nbsp;

---
### Create a Yap Broker

> [!Note]
> _Making a Yap Broker is optional, but will be required to use some of Yap's features, such as child-safe text or 3rd party audio engines._
- Create a new Blueprint inheriting from `UYapBroker`.
- Override any of its functions you need (you may not need any of them!)
- Open Project Settings, go to `Yap`, and assign your broker class under the `Core` category.

&nbsp;

---
### Create a Conversation Handler

> [!NOTE]
> _The way you implement Conversation Handlers may vary wildly, depending on your project and your game's architecture. This quick-start assumes you have nothing, and offers one possible way to use Yap._
- Create one or more widget blueprints capable of displaying speech text.
- Apply the Conversation Handler interface to the blueprint.
- Implement the interface events, and make them run your UI.

---
### Register your Conversation Handler with Yap

- By any means you prefer, create an instance of your class that implements `IYapConversationHandler`, get the Yap Subsystem (world subsystem), and call `Register Conversation Handler` with your conversation handler object.
- If you don't have an easy way to instantiate and register your conversation handler already, you might consider using your Yap Broker class to contain and manage it. The Yap Broker contains an `Initialize` function in which you can do anything you want, such as creating your conversation handler and registering it to the Yap Subsystem.