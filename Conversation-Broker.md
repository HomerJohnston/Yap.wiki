Yap needs something to interact with your game. The most simple option is to create a "Conversation Broker" class that runs your game's dialogue UI. To do this, create a class (or blueprint) inheriting from `UYapConversationBrokerBase` and override its functions.

> [!Note]
> _You need to assign your Conversation Broker class within Project Settings (Yap category) in order for Yap to use it._

On BeginPlay, Yap will automatically create and manage an instance of your specified Conversation Broker class. Then, when Yap nodes execute in a Flow Graph, Yap will execute appropriate functions on the Conversation Broker.

The Conversation Broker's functions are shown below. You are responsible to make the below functions actually do things in your game. What you do is completely up to you; Yap is a fully game-agnostic system which is simply running on its own, emitting and receiving events.

Conversation brokers can be coded in either C++ or Blueprint.

---
### OnConversationBegins
![image](https://github.com/user-attachments/assets/716b89a6-8d3d-4f4e-b13b-2357a262ced3)

Use this event to open a conversation pane.

Inputs:
ConversationName - an optional gameplay tag which can be used for any purpose in your game.

---
### OnConversationEnds
![image](https://github.com/user-attachments/assets/d7aded7a-97a9-4de6-8429-bc7c663ca034)

Use this event to close a conversation pane.

Inputs:
ConversationName - an optional gameplay tag which can be used for any purpose in your game.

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
