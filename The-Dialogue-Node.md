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

### Speaker Character & Directed At Character
Drag a Yap Character asset onto the main speaker widget to set the speaker. Optionally, drag another Yap Character asset onto the smaller inset widget (invisible) to set a "directed at" character.

### Dialogue and Title Text
Click on the text area to bring up the dialogue editor.

### Child-Safe Data
Click on the child button to enable child-safe data for the fragment. The normal node will always display regular (mature) content. ToolTips can display both the mature and child-safe content side-by-side. If you click on the text fields to edit them with child-safe data enabled, two text editors will appear. The child-safe text will be on the bottom:
