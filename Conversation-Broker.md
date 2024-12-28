Yap requires a way to interface with your game. This is preferably achieved by a "Conversation Broker" which you can code to spawn and populate your game's UI. To use a Conversation Broker, create a class (or blueprint) inheriting from `UYapConversationBrokerBase` and override its functions.

> [!Note]
> _You need to assign your Conversation Broker class within Project Settings (Yap category) in order for Yap to use it._

On BeginPlay, Yap creates an instance of your specified Conversation Broker class. Then when things happen in a Flow Graph, such as a `Start Conversation` or `Dialogue` node running, it executes appropriate functions on the Conversation Broker. 

You are responsible to make the below functions actually do things in your game. What you do is completely up to you; Yap is an agnostic system which is simply running, emitting and receiving events.

Conversation brokers can be coded in either C++ or Blueprint. Blueprint nodes are shown below.

---
### OnConversationBegins
![image](https://github.com/user-attachments/assets/716b89a6-8d3d-4f4e-b13b-2357a262ced3)

Use this event to open a conversation pane.

---
### OnConversationEnds
![image](https://github.com/user-attachments/assets/d7aded7a-97a9-4de6-8429-bc7c663ca034)

Use this event to close a conversation pane.

---
### OnDialogueBegins
![image](https://github.com/user-attachments/assets/950c7684-4f94-4e44-8f97-c32eb4376bbd)

Use to display dialogue in your game, such as creating a floating speech widget over an actor, or adding dialogue entries to a conversation pane.

---
### OnDialogueEnds
![image](https://github.com/user-attachments/assets/2fa2a128-2034-448b-b358-90de89dddca7)

Use this to stop displaying dialogue in your game, such as destroying a floating speech widget, or moving dialogue entries into a different log.

---
### OnPromptOptionAdded
![image](https://github.com/user-attachments/assets/8744b9b1-6932-497e-bfa2-b171886875d0)

Use this to add selectable player speech entries to a conversation pane.

---
### OnPromptOptionsAllAdded
![image](https://github.com/user-attachments/assets/89a33d75-340d-4c5c-9354-4fb9acbb07df)

Use this to run any logic you need after all player speech entries have been added (for example, if there is only one speech option, you could check for this here, and automatically run that single option).

---
> [!Note]
> If preferred, you can change any of the above events to functions in the blueprint graph.
