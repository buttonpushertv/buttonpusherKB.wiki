
<a name="toc"></a>
### Table of Contents

1. [The Scripts Overview](#the-scripts-overview)
1. [Settings for Creative Cloud Apps](#settings-for-creative-cloud-apps)
1. [The HotKeys](#the-hotkeys)
   1. [App-Specific](#app-specific)
      * [Premiere Pro](#premiere-pro)
      * [Illustrator](#illustrator)
      * [Making Your Own](#making-your-own)

### The Scripts Overview

Let's discuss what the scripts here do and what they're for.

Here is a list of some of the scripts I use in this collection:

`MASTER-SCRIPT.ahk` - this is the master script that drives and controls everything in the suite.
`SCRIPTS-PPRO\PREMIERE-PRO-HOTKEYS.ahk` - Hotkeys for Premiere Pro
`SCRIPTS-ILLUS\ILLUS-HOTKEYS.ahk` - Hotkeys for Illustrator

Read on to learn about the HotKeys I'm using.

[Top](#toc)
___

### Settings for Creative Cloud Apps

If you're doing a deep dive on my setup, then one of the biggest changes I've introduced are the massively reconfigured keyboard setups I use. The one that is most radically changed is the keyboard for Premiere Pro. Here's a peek at my keyboard layout:

![](images/KBF2-PPRO-peek.png)

Essentially, I've set my keyboard up to put most of the regular commands under my left hand. That allows me to keep my right hand on the mouse and left hand on the keyboard. By shoving it all over to the left, my hand also has to make minimal movements (eliminating things like Shift-0 etc.). It's a work in progress but I'm getting closer to migrating everything over to the left side. I've recently started using a [KinesisGaming Freestyle Edge](https://gaming.kinesis-ergo.com/product/freestyle-edge/) split keyboard (sadly I have only the single color version - no RGB love for me). I did this for the comfort but also to help force me to keep my left hand on the left side of the keyboard.

You will find my Premiere settings in `SUPPORTING-FILES\SETTINGS-PREMIERE`.

I am working on updating my After Effects settings to mimic the Premiere Pro keyboard as much as possible. I'll add that when it's ready.

[Top](#toc)
___

### The HotKeys

So, hotkeys. That's what this is really about. `MASTER-SCRIPT.ahk` contains a set of hotkeys that works across multiple apps. There are also some that have some app specific triggers. Here's the list with some explanations:

(**META** - I use CapsLock & ScrollLock like shift for many of my Hotkeys. [Explanation](meta-concepts#caps-scroll-lock-mods))

`HotKey`| Description
--------|----------
`CAPSLOCK & Q` |  Exit MASTER-SCRIPT and child AHK Scripts
`CAPSLOCK & F11` or |  Open the Settings GUI for MASTER-SCRIPT.AHK
`SCROLLLOCK & F11` | same as above - see below
`CAPSLOCK & F12` or |  Open BPTV-LAUNCHER
`SCROLLLOCK & F12`  | same as above
`CAPSLOCK & BACKSPACE` or |  Reload MASTER-SCRIPT.ahk
`SCROLLLOCK & BACKSPACE`  |  same as above
  |  *The 2 hotkeys below are mostly for me, so you'll probably want to change them.*
`CAPSLOCK & E` |  Send 'ben@buttonpusher.tv' as text  - you probably will want to change this for yourself
`CAPSLOCK & B` |  Send 'buttonpusher' as text - you probably will want to change this for yourself
  |  *This is a useful little shortcut. You can format the time to display a variety of ways.*
`CAPSLOCK & T` |  Send time & date as text - like this 04:46 PM - 2019-Sep-13
  |  *Getting things under the left hand*
`CAPSLOCK & V` |  Backspace Key
`CAPSLOCK & C` |  Delete Key
  |  *There was a reason for this at some point but now I forget why.* _Comment Ur Codez!_
`CAPSLOCK & WHEELDOWN` |  Send Control+Page Down
`CAPSLOCK & WHEELUP` |  Send Control+Page Up
  |  A side effect of using Capslock as a modifier is that it gets left toggled on more often [Explanation](meta-caps-scroll-lock-mods#capslockcheck)
`CAPSLOCK & P ` |  Toggle CapsLockCheck on or Off
  |  *IMHO, one of the most magical things I've made for this suite. It pops up a Cheat Sheet* [Explanation](meta-concepts#cheat-sheets)
`CAPSLOCK & F1` | Display a Text File CheatSheet of MASTER-SCRIPT AutoHotKeys based on Location setting.
`CAPSLOCK & F2` | Display an image CheatSheet of App Specific Keyboard Shortcuts (In-app and AHK)
`CAPSLOCK & F3 ` | Display a Text File CheatSheet of App Specific AutoHotKeys
`CAPSLOCK & F4` | Display an image CheatSheet based on System Location Setting
  |  *Recently these 2 hotkey combos have stopped working - don't know why*
`WIN+CTRL+SHIFT+F` | Nuke Firefox
`WIN+CTRL+P ` | Nuke Premiere
  |  These two hotkey definitions do a cool thing - [Explanation](meta-concepts#block-left-win-and-alt)
  `~LALT` | Blocks Left Alt/Win key from triggering the Start Menu when pressed by itself.
  `~LWIN` | The Right Alt/Win key will still work in the default fashion.

*2 Hotkeys for the same function?* - There are 2 hotkeys defined here because on my split keyboard it's easier to use ScrollLock & on my Kira/Preonic keyboards it's easier to use CapsLock.

[Top](#toc)
___

### App-Specific

[Top](#toc)
___

### Premiere Pro

[Top](#toc)
___

### Illustrator

[Top](#toc)
___

### Making Your Own

[Top](#toc)
