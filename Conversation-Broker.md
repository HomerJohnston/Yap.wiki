Yap requires a way to interface with your game. This is preferably achieved by a "Conversation Broker" which you can code to spawn and populate your dialogue UI. To use this, create a class (or blueprint) inheriting from `UYapConversationBrokerBase` and override its functions. The conversation broker class is used to help Yap communicate with your game. The broker contains five simple functions, you should use these as follows:

- `OnConversationBegins`
  - Use to open conversation pane
- `OnConversationEnds`
  - Use to close a conversation pane
- `OnDialogueBegins`
  - Use to display dialogue in your game (create a floating speech widget over an actor or add dialogue to a conversation pane)
- `OnDialogueEnds`
  - Stop displaying dialogue in your game (destroy a floating speech widget or move dialogue into a scrolling log)
- `OnPromptOptionAdded`
  - Add selectable player speech options to a conversation pane
- `OnPromptOptionsAllAdded` 
 - Use this to run any logic you want after all player speech entries have been added (for example, if there is only one speech option, you could check for this here and automatically choose/run that single option)

> [!Note]
> After creating a Conversation Broker class, you need to open Project Settings, go to the Yap category, and assign the Conversation Broker class for Yap to use it.

This is how Yap works: on BeginPlay, it creates an instance of your specified Conversation Broker class. Then when things happen in a Flow Graph, such as a "Start Convo" node or a "Dialogue" node running, it executes the above functions on its Conversation Broker instance. 

You are responsible to make the above functions actually do things in your game (Bring Your Own UI). How you do this is completely up to you; Yap is a relatively simple system which is just running and emitting events.