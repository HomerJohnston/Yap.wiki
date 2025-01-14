Yap needs a way to interact with your game. To do this, it provides a "Broker" class `UYapBrokerBase` that will be used to run your game's dialogue UI. You are responsible to create a class (or blueprint) inheriting from `UYapBrokerBase`, and override its functions. On BeginPlay, Yap will automatically create and manage an instance of the Broker class. Then, when Yap nodes execute in a Flow Graph, Yap will execute appropriate functions on the Conversation Broker.

The Broker's functions are shown below. **You are responsible to make these functions do things in your game**. The broker can be coded in either C++ or Blueprint.

> [!Warning]
> _You must assign your Yap Broker class within project settings (in the Yap category) for Yap to use it!_

> [!Note]
> _Any of the red events below can be changed to functions; doing so will make it much easier to reference the function inputs!_

---
### 1) OnConversationBegins
![image](https://github.com/user-attachments/assets/716b89a6-8d3d-4f4e-b13b-2357a262ced3)

Use this event to open a conversation pane.

- ConversationName - an optional gameplay tag to identify this conversation, which can be used for any purpose in your game.

---
### 2) OnConversationEnds
![image](https://github.com/user-attachments/assets/d7aded7a-97a9-4de6-8429-bc7c663ca034)

Use this event to close a conversation pane.

- ConversationName - _Per above._

---
### 3) OnDialogueBegins
![image](https://github.com/user-attachments/assets/5b388acd-e7c7-4dcf-ac1d-cc610675178f)

Use to display dialogue in your game, such as creating a floating speech widget over an actor, or adding dialogue entries to a conversation pane.

- Conversation - _Per above._
- Dialogue Handle - A handle for the running dialogue event. The handle contains a bool indicating whether this dialogue can be skipped. The handle can be passed to the Yap Subsystem to attempt to skip running dialogue.
- Directed At - Optional information about who is being spoken to.
- Speaker - A *Yap Character* asset representing the person talking.
- Mood Key - A gameplay tag, intended to represent the speaker's mood, which can be used for any purpose.
- Dialogue Text - Actual spoken text
- Title Text - Optional title text (usually only used for player prompts)
- Dialogue Time - The expected runtime of this dialogue; does NOT include any post-speaking padding time.
- Dialogue Audio Asset - Optional asset, intended to contain a sound wave or similar asset.

---
### 4) OnDialogueEnds
![image](https://github.com/user-attachments/assets/2fa2a128-2034-448b-b358-90de89dddca7)

Use this to stop displaying dialogue in your game, such as destroying a floating speech widget, or moving dialogue entries into a different log.

- ASDF
---
### 5) OnPromptOptionAdded
![image](https://github.com/user-attachments/assets/8744b9b1-6932-497e-bfa2-b171886875d0)

Use this to add selectable player speech entries to a conversation pane.

---
### 6) OnPromptOptionsAllAdded
![image](https://github.com/user-attachments/assets/89a33d75-340d-4c5c-9354-4fb9acbb07df)

Use this to run any logic you need after all player speech entries have been added (for example, if there is only one speech option, you could check for this here, and automatically run that single option).

