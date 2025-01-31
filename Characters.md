### Introduction

To use Yap, you will need one or more character assets. Create these in the content browser like usual.

![Character](https://github.com/user-attachments/assets/5b00f11f-533e-4b07-9912-1cc715e1da82)

&nbsp;

---
### Yap Character Actor Component

To make it easier to find your characters in the world, you can add a Yap Character Component to them. This component will self-register itself to the Yap Subsystem on BeginPlay, and contains an **Identity Tag** which will allow Yap to find your character in the world. Speaking characters actors should have this component added with the same identity tag as the character asset. Here's a details view of an actor placed in the world with this set up:

![image](https://github.com/user-attachments/assets/f6b40f0a-1c74-4ad3-b5ff-09bc4328ec0e)

With these in-place, you can locate your character component easily with the Yap Subsystem, e.g. if you wish to play audio on it, or attach a speech bubble:

![image](https://github.com/user-attachments/assets/294732c7-c8dc-4930-b7a5-afbc39860d2d)

// TODO - custom K2 node which returns the actor instead of only the component?