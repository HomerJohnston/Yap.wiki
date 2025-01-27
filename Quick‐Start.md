### Introduction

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

- Create a new class or blueprint inheriting from `UYapBroker`.
- Override any of its functions that interest you (see the tooltips for further explanation).
- Open Project Settings, go to `Yap`, and assign your broker class under the `Core` category.

> [!Note]
> _Making a Yap Broker is required, however, you may not need to implement anything on it. You will, however, be required to implement some of its functions if you want to use specific Yap features, like child-safe text or interfacing with 3rd party audio engines._

> [!Tip]
> _Most of the broker's functions exist only to allow you to resolve unusual use-cases only. You may never need to implement all of them. You should try using Yap without implementing or overriding any of them first!_

&nbsp;

![image](https://github.com/user-attachments/assets/7163ff0b-f625-4f9e-98e5-c1366da4e956)

&nbsp;

---
### Create a Conversation Handler

- Create one or more widget blueprints capable of displaying speech text.
- Apply the Conversation Handler interface to the blueprint.
- Implement the interface events, and make them run your UI.

> [!NOTE]
> _The way you implement Conversation Handlers may vary wildly, depending on your project and your game's architecture. This quick-start assumes you have nothing, and offers one possible way to use Yap._

![image](https://github.com/user-attachments/assets/f83cadd3-2316-4358-854a-0995bfd29fa6)

In this image I have applied a Conversation Handler interface to a widget blueprint. The widget blueprint represents an all-encompassing conversation UI to display chat text. When possible, it is recommended to pass the data input (`In` data pin) into a function and use a macro to cleanly assign all of the input data to local vars. Some of the conversation handlers have lots of input data and trying to pull all of it from the red event node may be very messy. 

As a partial example, here's a portion of the OnSpeakingBegins function from the above screenshot. Ultimately, your game will be responsible to take Yap's output data (which is just dialogue information - speaker info, text info, etc.) and run your own UI, sounds, conversation logging, etc., however you need to.

![image](https://github.com/user-attachments/assets/2b7b6291-ef4b-4d1e-b6f8-b306a84d2881)

&nbsp;

---
### Register your Conversation Handler with Yap

- By any means you prefer, create an instance of your class that implements `IYapConversationHandler`, get the Yap Subsystem (world subsystem), and call `Register Conversation Handler` with your conversation handler object.
- If you don't have an easy way to instantiate and register your conversation handler already, you might consider using your Yap Broker class to contain and manage it. The Yap Broker contains an `Initialize` function in which you can do anything you want, such as creating your conversation handler and registering it to the Yap Subsystem.

As an example, in the image below I've decided to simply use my Yap Broker to handle my game's conversation UI. In the Initialize event I create a conversation panel widget, which itself implements `IYapConversationHandler`, and then register it to my Yap Subsystem.

&nbsp;

![image](https://github.com/user-attachments/assets/bdd86f4a-fb73-4545-bd31-2752efeb9c14)
