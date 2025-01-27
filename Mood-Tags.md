### Introduction

Yap supports the use of optional "mood tags". These are simple gameplay tags that are supplied along with dialogue events. As of this writing, only one tag is stored per fragment. Your game can use mood tags however you wish; the original intent is to select different character portrait images, or to control character animations or behavior during dialogue.

Yap comes with 15 generic mood tags pre-set as default.

&nbsp;

---
### Custom Mood Tags

Yap easily supports custom tags. In project settings you will find Yap's mood tags. To use custom tags, simply edit the list as normal gameplay tags:

![image](https://github.com/user-attachments/assets/afe33720-89dd-4424-b1d6-29d02ce70348)

&nbsp;

---
### Custom Mood Tag Icons for Editor
You will also want to setup custom icons for your custom tags. To do this, set the `Mood Tags Icon Path` folder to somewhere in your project, such as a  `Resources` folder beside your .uproject file. Then populate this folder with .png or .svg files with filenames exactly matching your custom mood tags. You can find Yap's default mood icons in `Yap\Resources\DefaultMoodTags` for reference (and this is the folder Yap will look in when `Mood Tags Icon Path` is unset). You may need to restart Unreal Editor for it to properly find your new image files.