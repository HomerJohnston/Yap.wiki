&nbsp;

![image](https://github.com/user-attachments/assets/083280d5-7406-483d-8b9e-44d624d387c9)

The heart of Yap is the `Dialogue Node`. This node will define and play speech. A new dialogue node will look like this.

&nbsp;

---
### Fragments & Bits
![AddFragments](https://github.com/user-attachments/assets/0b3090e9-1e62-44d7-9a73-82225cb7fd2f)

Individual pieces of a dialogue node are called "fragments". Each Dialogue Node can contain one or more fragments. Add more fragments by clicking on the **+** button or by clicking on separator lines.

The actual dialogue data (speech text, audio information, time settings, etc.) are stored inside of a Fragment in a struct called a Bit. The fragment stores other data such as run counts & limits, the fragment's tag, and entry conditions.

&nbsp;

---
### Master Mode
![ToggleMasterMode](https://github.com/user-attachments/assets/cc551ec8-89a5-4d69-863e-60a7ab01dde1)

A Dialogue node has two master modes: **Talk** and **Player Prompt**. The Talk mode is used to simply play dialogue. The Player Prompt mode is used to display choices for the player and await a response. The Player Prompt mode removes the main output pin and replaces it with individual output pins on each fragment. Switch between the two master modes by clicking on the mode button.

&nbsp;

---
### Talk Mode - Sequence Method
![ToggleTalkSequencing](https://github.com/user-attachments/assets/b1c0d515-b69c-4b49-abf2-468ce42e2fb7)

Click on the button to cycle the Talk sequencing method. A Talk node has three sequencing methods:
- **Play All**: attempts to play every fragment from top to bottom in succession, executing the Out pin afterwards.
- **Select One**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single successful fragment.
- **Stop on failure**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single failed fragment.

&nbsp;

---
### Character Settings
![SettingCharacters](https://github.com/user-attachments/assets/1013d27d-94e0-49aa-a263-3cb0cd123bed)

- Click on the speaker button, or drag a Yap Character asset onto the speaker button, to set the speaker. 
- Optionally, do the same for the smaller invisible inset "Directed At" widget to set a "directed at" character.
- Select a mood for the speaker using the combo-button.

&nbsp;

---
### Dialogue Settings
![DialogueEditing](https://github.com/user-attachments/assets/5447ed6a-b1b1-4cc9-975d-75008338a079)

- Click on the text area to bring up the dialogue editor.
- Enter speech text, title text (e.g. for player prompt menu entries), and adjust time settings if needed.
- Note that "text time" is estimated based on the word count of the dialogue.
- Green Defaults icons mean that time preferences from project settings will be used.
- Pale colored icons indicate which method will actually be used (audio asset time, text time, or manual time).

&nbsp;

---
### Child-Safe Data
![ChildSafe](https://github.com/user-attachments/assets/34ceb33a-cb10-4466-86d4-f031c34b0241)

Click on the baby button to enable child-safe data for the fragment. Any dialogue elements which are set but do not have child-safe data will be highlighted in red. If you click on the text area with child-safe data enabled, two dialogue editors will appear, side-by-side. 

The graph node will always show regular mature dialogue at edit-time. During play, it will show whatever your game is set to use, as determined by your Yap Broker.

&nbsp;

---
### Audio
![SettingAudio](https://github.com/user-attachments/assets/95c926e7-5f4b-4d1c-ac94-34b3049bb092)

When audio is set *or* when project settings require audio assets, a triangular corner icon will appear on the text area. The triangle will be colored when there is a problem (either project settings require audio and none is set, or child-safe data is required but is not set).

![AudioDragDrop](https://github.com/user-attachments/assets/f13f6b0c-61ea-4db1-aa9f-2e05a4ca35f2)

You can also drag audio assets from your content browser onto the node. Drag them onto the main text area to assign them to normal mature speech, drag them onto the child-safe button to assign them to child-safe speech.

&nbsp;

---
### Entry Conditions
![Conditions](https://github.com/user-attachments/assets/6fb7127c-1167-4a50-aa4d-251b62dfb127)

Use the activation counter to set a limit on how many times the whole node, or an individual fragment, can run. Use the Conditions bar to add a condition to the whole node, or to an individual fragment.

If a node is set up in a way that it might be possible for nothing to run (if the main node has conditions; or if every fragment has conditions), a bypass output will appear in the bottom right.

&nbsp;

---
### Tags
![Tags](https://github.com/user-attachments/assets/bd37a77f-b002-42b0-a8ec-ab6d412f67a2)

Tags can be set on the dialogue node and on each fragment. These can be referenced in your game code, and can also be used by other Yap nodes such as the "Replace Fragment" node to modify contents of a fragment at runtime. This is useful if you want to e.g. optionally change some "Hello" text after the first introduction is made, without the complexity of dealing with extra fragments and conditions to choose.

Yap includes a bespoke "typable" tag editor. This automatically adds and removes tags from your project. Tags are automatically nested under a parent tag, default `Yap.Dialogue`, which is controllable in project settings. If you unset a tag, you will be prompted if you want to either add a redirect, or delete the old tag, depending on whether it is referenced elsewhere in your project.

&nbsp;

---
### Progression Settings
![ProgressionSettings](https://github.com/user-attachments/assets/5e62e997-10fd-4969-9929-8b5177b60445)

Fragments contain two boolean settings: `bSkippable`, and `bAutoAdvance`. Skipping a fragment will instantly advance through both the speaking time and the padding time, while still executing all normal system callbacks as if they had ran in full. Fragments which are auto-advanceable will run the next fragment (or output pin if it's the last fragment) automatically after any padding time is complete.

&nbsp;

---
### Speech Start / Stop Pins
![StartEndPins](https://github.com/user-attachments/assets/6776fbf8-7a55-453a-b306-5447b85a597d)

Every fragment has two hidden pins that can be executed when speaking begins and finishes (before padding time starts). Click on the buttons to turn these pins on (this behavior is a small graph optimization; pin objects are expensive to refresh). Any unconnected pins will be red, and will be destroyed automatically when you save the graph.