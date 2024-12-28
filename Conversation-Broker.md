Yap requires a way to interface with your game. This is preferably achieved by a "Conversation Broker" which you can code to spawn and populate your dialogue UI. To use this, create a class (or blueprint) inheriting from `UYapConversationBrokerBase` and override its functions.

> [!Note]
> After creating a Conversation Broker class, you need to open Project Settings, go to the Yap category, and assign the Conversation Broker class for Yap to use it.

The conversation broker class is used to help Yap communicate with your game. The broker contains five simple functions, you should use these as follows:
- `OnConversationBegins` - Open up a conversation pane
- `OnConversationEnds` - Close a conversation pane
- `OnDialogueBegins` - Display dialogue in your game (e.g. create a floating dialogue widget over a character, or add a dialogue entry into a conversation pane)
- `OnDialogueEnds` - Stop displaying dialogue in your game (e.g. destroy a floating dialogue widget over a character or move running dialogue off to a log in a conversation pane) 
- `OnPromptOptionAdded` - Add chooseable player speech options to a conversation pane
- `OnPromptOptionsAllAdded` - Use this to run any logic you want after all player speech entries have been added (for example, if there is only one speech option, you could check for this here and automatically choose/run that single option)

The way Yap works is simple: first, it creates an instance of the Conversation Broker on BeginPlay. Then when things happen, such as a "Start Convo" node runs, or a "Dialogue" node runs, it executes these functions on the conversation broker. Your task will be to make these functions do things to your game; the conversation start/end events should be used, for example, to open or close a conversation UI. The dialogue start/end events should be used, for example, to either populate text into the conversation panel (if a conversation is running) or to display speech above characters in your game (if no conversation is running). How you do this is completely up to you; Yap is little more than a simple engine which is running and emitting events.