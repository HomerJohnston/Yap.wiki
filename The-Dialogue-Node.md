# Introduction
The heart of Yap is the `Dialogue Node`. This node will define and play dialogue. A new dialogue node will look like this:

![image](https://github.com/user-attachments/assets/201d7aad-1780-4d7e-8b96-96388fa7bc66)

# Fragments
Individual pieces of dialogue are called "fragments". Each Dialogue Node can contain one or more fragments. Add more fragments by clicking on the **⊕** button or by clicking on separator lines:

![105df7ac6ede76d0fd79355c16c5fb69](https://github.com/user-attachments/assets/01edb053-601e-4d74-8871-97a630aa4995)

# Master Mode
A Dialogue node has two master modes: **Talk** and **Player Prompt**. The Talk mode is used to simply play dialogue. The Player Prompt mode is used to display choices for the player and await a response. The Player Prompt mode removes the main output pin and replaces it with individual output pins on each fragment. 

Switch between the two master modes by clicking on the button:

![image](https://github.com/user-attachments/assets/d6db4a6d-ff33-4a06-84ec-43f1ab8aeba0)

## Talk Mode - Sequencing Modes
A Talk node has three sequencing modes.
- **Play All**: attempts to play every fragment from top to bottom in succession, executing the Out pin afterwards.
- **Select One**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single successful fragment.
- **Stop on failure**: attempts to play every fragment from top to bottom, stopping and executing the Out pin after a single failed fragment.

Click on the button to cycle the Talk sequencing mode:

![289c7c4261267c1850d4df7532dad387](https://github.com/user-attachments/assets/f475bc05-eb82-4e28-8289-07cd458f0f68)

# Other Controls

## Setting Fragment Data

### Speaker and Directed At
Drag a Yap Character asset onto the main speaker widget to set the speaker. Optionally drag another Yap Character asset onto the smaller inset widget (invisible by default) to set it:

### Dialogue and Title Text
Click on the editable texts and type in contents. These are normal FText properties.

### Child-Safe Data
Click on the child button to enable child-safe data for the fragment. The normal node will always display regular (mature) content. ToolTips can display both the mature and child-safe content side-by-side. If you click on the text fields to edit them with child-safe data enabled, two text editors will appear. The child-safe text will be on the bottom:
