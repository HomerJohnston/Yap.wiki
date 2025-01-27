---
### Introduction

Yap supports the use of optional "mood tags". These are simple gameplay tags that are supplied along with dialogue events. As of this writing, only one tag is stored per fragment. Your game can use mood tags however you wish; the original intent is to select different character portrait images, or to control character animations or behavior during dialogue.

Yap comes with 15 generic mood tags pre-set as default.

&nbsp;

---
### Custom Mood Tags

Yap easily supports custom tags. In project settings you will find Yap's mood tags:

![image](https://github.com/user-attachments/assets/e9b8bce7-753c-404d-9b69-bd829fb930d0)

To use custom tags, simply edit your project's gameplay tags. 

### Custom Mood Tag Icons for Editor
You will also want to setup custom icons for your custom tags. To do this, set the `Mood Tags Icon Path` folder to somewhere in your project, such as your project's resources folder. Then populate this folder with .png or .svg files with filenames exactly matching your custom mood tags. You can find Yap's default mood icons in `Yap\Resources\DefaultMoodTags` for reference (and this is the folder Yap will look in when `Mood Tags Icon Path` is unset).