This page offers generic high-level instructions on how to make Yap work in your project.

&nbsp;

---
### Prerequisites
- Unreal 5.4 or later
- Gameplay Tags enabled in your project
- FlowGraph plugin installed in your project

&nbsp;

---
### Creating a Yap Broker
- Create a new Blueprint inheriting from `UYapBroker`.
- Override any of its functions you need (you may not need any of them!)
- Open Project Settings, go to `Yap`, and assign your broker class under the `Core` category.

&nbsp;

---
### Creating a Conversation Handler

> [!NOTE]
> _The way you implement Conversation Handlers may vary wildly, depending on your project and your game's architecture. This quick-start assumes you have nothing, and offers one possible way to use Yap._
- Create one or more widget blueprints capable of displaying speech text.
- Apply the Conversation Handler interface to the blueprint.
- Implement the interface events, and make them run your UI.