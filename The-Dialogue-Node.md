# Introduction
![image](https://github.com/user-attachments/assets/083280d5-7406-483d-8b9e-44d624d387c9)

The heart of Yap is the `Dialogue Node`. This node will define and play speech. A new dialogue node will look like this.

&nbsp;

# Fragments & Bits
![AddFragments](https://github.com/user-attachments/assets/0b3090e9-1e62-44d7-9a73-82225cb7fd2f)

Individual pieces of a dialogue node are called "fragments". Each Dialogue Node can contain one or more fragments. Add more fragments by clicking on the **+** button or by clicking on separator lines.

The actual dialogue data (speech text, audio information, time settings, etc.) are stored inside of a Fragment in a struct called a Bit. The fragment stores other data such as run counts & limits, the fragment's tag, and entry conditions.

&nbsp;

# Master Mode
![ToggleMasterMode](https://github.com/user-attachments/assets/cc551ec8-89a5-4d69-863e-60a7ab01dde1)

A Dialogue node has two master modes: **Talk** and **Player Prompt**. The Talk mode is used to simply play dialogue. The Player Prompt mode is used to display choices for the player and await a response. The Player Prompt mode removes the main output pin and replaces it with individual output pins on each fragment. Switch between the two master modes by clicking on the mode button.

&nbsp;

### Talk Mode - Sequence Method
![ToggleTalkSequencing](https://github.com/user-attachments/assets/b1c0d515-b69c-4b49-abf2-468ce42e2fb7)

Click on the button to cycle the Talk sequencing method. A Talk node has three sequencing methods:
- **Play All**: attempts to play every fragment from top to bottom in succession, executing the Out pin afterwards.
- **Select One**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single successful fragment.
- **Stop on failure**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single failed fragment.

&nbsp;

# Other Controls

## Setting Fragment Data

### Character Settings
![SettingCharacters](https://github.com/user-attachments/assets/1013d27d-94e0-49aa-a263-3cb0cd123bed)

- Click on the speaker button, or drag a Yap Character asset onto the speaker button, to set the speaker. 
- Optionally, do the same for the smaller invisible inset "Directed At" widget to set a "directed at" character.
- Select a mood for the speaker using the combo-button.

&nbsp;

### Dialogue Settings
![DialogueEditing](https://github.com/user-attachments/assets/5447ed6a-b1b1-4cc9-975d-75008338a079)

- Click on the text area to bring up the dialogue editor.
- Enter speech text, title text (e.g. for player prompt menu entries), and adjust time settings if needed.
- Note that "text time" is estimated based on the word count of the dialogue.
- Green Defaults icons mean that time preferences from project settings will be used.
- Pale colored icons indicate which method will actually be used (audio asset time, text time, or manual time).

&nbsp;

### Child-Safe Data
![ChildSafe](https://github.com/user-attachments/assets/34ceb33a-cb10-4466-86d4-f031c34b0241)

Click on the baby button to enable child-safe data for the fragment. Any dialogue elements are set but do not have child-safe data, they will be highlighted in red. The node will always show regular (mature) dialogue at edit-time. If you click on the text area with child-safe data enabled, two text editors will appear. 

&nbsp;

### Audio
![SettingAudio](https://github.com/user-attachments/assets/95c926e7-5f4b-4d1c-ac94-34b3049bb092)

When audio is set *or* when project settings require audio assets, a triangular corner icon will appear on the text area. The triangle will be colored when there is a problem (either project settings require audio and none is set, or child-safe data is required but is not set).