# Introduction
![image](https://github.com/user-attachments/assets/c35e0ac7-eeb4-4cd2-9d2d-653f42440672)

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

### Talk Mode - Sequencing Modes
![69f25dc9d31bbe74f080995fdd5ff5e7](https://github.com/user-attachments/assets/a911009f-cb45-4d82-9488-04587697801e)

Click on the button to cycle the Talk sequencing mode. A Talk node has three sequencing modes:
- **Play All**: attempts to play every fragment from top to bottom in succession, executing the Out pin afterwards.
- **Select One**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single successful fragment.
- **Stop on failure**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single failed fragment.

&nbsp;

# Other Controls

## Setting Fragment Data

### Speaker Character & Directed At Character
Drag a Yap Character asset onto the main speaker widget to set the speaker. Optionally, drag another Yap Character asset onto the smaller inset widget (invisible) to set a "directed at" character:

### Dialogue and Title Text
Click on the editable texts and type in contents. These are normal FText properties.

### Child-Safe Data
Click on the child button to enable child-safe data for the fragment. The normal node will always display regular (mature) content. ToolTips can display both the mature and child-safe content side-by-side. If you click on the text fields to edit them with child-safe data enabled, two text editors will appear. The child-safe text will be on the bottom:
