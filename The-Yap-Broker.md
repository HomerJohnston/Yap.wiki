Yap needs a way to interact with the _backend_ of your game and perform other utility functions. To do this, it provides a "Broker" class, `UYapBrokerBase`. You are responsible to create a class (or blueprint) inheriting from `UYapBrokerBase`, and override its functions. On BeginPlay, Yap will automatically create and manage an instance of the Broker class.

The Broker's main functions are listed below. Additional functions may be added over time. The broker can be coded through any mixture of C++ or Blueprint. Note that C++ overrides of any function will supersede any blueprint function implementations of the same function (it does NOT use BlueprintNativeEvent).

> [!Warning]
> _You must assign your Yap Broker class within project settings for Yap to use it!_

> [!Note]
> _The Yap Broker is optional. If you do not need any of its functions, you do not need to create one._

&nbsp;

---
### ❖ Initialize

This is a function in which you can run any system initialization logic you want. If you do not have any dialogue system existing you might choose to have your Yap Broker spawn and hide your conversation UI here. This function does nothing by default.

&nbsp;

---
### ❖ Use Mature Dialogue

If your game uses mature and child-safe dialogue, you will need to override this function to read and return the current setting from your game.

&nbsp;

---
### ❖ Calculate Word Count

This is an optional function you can use if you want to override how Yap calculates the word count of dialogue text. This can help you control the speech time of each dialogue fragment. The default implementation may work well for English, and similar worded languages, but might not work well for all languages.

&nbsp;

---
### ❖ Get Playback Speed

If your game has settings to adjust the speed of speech playback, you will need to override this function to read and return the current setting from your game.

&nbsp;

---
### ❖ Get Audio Asset Duration

If your game uses a third-party audio system like Wwise or FMod and you are using dialogue audio, you will need to override this function to read and return the length of a given audio asset. The default implementation attempts to read the audio asset as an Unreal `USoundBase` asset.

&nbsp;

---
### ❖ Preview Audio Asset

If your game uses a third-party audio system like Wwise or FMod and you are using dialogue audio, you can optionally override this function to tell Yap how to play audio assets within the editor for preview purposes.
