The heart of Yap is the Dialogue Node. This node will be responsible for defining and playing all dialogue in the game.

Individual pieces of dialogue are called "fragments". One Dialogue Node can contain multiple fragments.

A Dialogue node has two master modes: Talk and Player Prompt. The Talk mode is used to simply play running dialogue. The Player Prompt mode is used to display choices for the player. Switch between the two modes by clicking on the button:



When in Talk mode, the node has three sequencing modes:
- Play All - attempts to play every fragment from top to bottom.
- Select One - attempts to play every fragment from top to bottom, stopping after a single successful run.
- Stop on failure - attempts to play every fragment from top to bottom, 