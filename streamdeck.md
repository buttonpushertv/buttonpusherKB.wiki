## buttonpusherKB StreamDeck Configuration

This is a brief overview of how I make use of the [Elgato StreamDeck](https://www.elgato.com/en/gaming/stream-deck) in my workflows. I have configurations for both the regular size & XL StreamDecks. Below I show some of the interfaces for my XL config. Essentially, the upper lefthand 3x5 is what I use for the Regular StreamDeck setup.

### StreamDeck XL

#### Premiere Pro Profile
For starters, this is definitely *in development*, I find that due thenature of the work I do - which is varied and not often the same kinds of tasks & steps - I want/need to be very careful about how many things I toss onto the StreamDeck.

At first, I loaded it up with all sorts of command shortcuts, but it quickly got unwieldy or became more of a drag to use. I have since settled on using it more as a trigger for some purpose-built scripts or as a way to access command that require more than a few keys to invoke.

Here is my Base Profile layer:
![PPRO-BASE](images/STREAMDECK-PROFILE-IMAGES/PPRO-BASE.png)

Starting at the top left, I'll break down some of the keys and how they fit into both this specific app's use & into my overall approach to using the StreamDeck.

Row 1/Col 1 - This **Default Profile** key shows up on most of my profiles. I always try to put it in the same location. It gives me a consistent way to get back to the profile I have set as my default profile. Due to the way the StreamDeck app works (and sometimes doesn't), I find that it can often get confused or stuck in a profile that it shouldn't or I want to do something that isn't on an app specific profile. This key, I think, is crucial to making the StreamDeck work fluidly into regular use. I only wish that there was a way to lock a profile on the device from time to time so that it doesn't change unless I let it. (NOTE-a way to sort of achieve this is open the StreamDeck Control Panel and set it on the panel you want to stay on. When the control panel is open, profile switching is disabled.)

Row 2/Col 1 - **Project Management** takes you to another profile - [see below](#project-management) that I use to manage 4 flexible project shortcuts. Again, this is to maintain consistency across the projects I work on. I use [Post-Haste](https://www.digitalrebellion.com/posthaste/) to create project folder hierarchies from a template. Once those sub-folders are created, the [Drake](drake) sub-system I've created allows you to jump to the individual folders within a project's hierachy quickly. *Consistency is key to staying organized.*

Rows 1 & 2/Col 2 through Col 8 - These keys tend to change based on the kinds of projects I'm doing. Some will stay the same for a while (*Prev Marker*, *Marker*, & *Next Marker*) and some will change depending on what I need to do for a given project. The 4 you see here have been the same for a while now as using Markers has become an important part of most jobs for me these days. That *In Point & Marker* key uses BarRaider's [SuperMacro](https://github.com/BarRaider/streamdeck-supermacro/blob/master/README.md) plugin to send a macro that will press the key to make a Marker, pause 500ms, and then press the key to mark an In point within Premiere. `{{5}}{{pause:500}}{{i}}`

*Source Mon* & *Program Mon* are leftovers from early days with the StreamDeck. TBH, I don't use them much and they can probably be removed.

Row 3/Col 1 - Just a quick and easy way to bring up the Keyboard Settings panel.

Row 3/Col 2 - Since Premiere doesn't have a way to link a saved effect preset to a keyboard shortcut, this gives me the ability to do that. This is the StreamDeck folder that gets loaded when you select *PPRO Presets*:
![PPRO-BASE](images/STREAMDECK-PROFILE-IMAGES/PPRO-Presets.png)

I pulled the *Preset Saving Technique* from [TaranVH's](https://github.com/TaranVH/2nd-keyboard) scripts and integrated it into my scripts. It works pretty much the same way. Essentially, when you save a preset using the *Save a Preset* key, it runs an AHK script that creates another stand-alone script that will invoke the bit of AHK code that will find the preset by name in Premiere and then move the mouse to get it and apply it to the timeline location you wish. It is a little bit wonky and doesn't always work, but it works well enough to be serviceable for me. YMMV. Again, I often change the Preset sub-folder depending on the project I'm on & I definitely could make more consistent use of things here, but it gives me a framework to build on. The keys called 'Disolves', 'Other Vid', 'Other Aud', and 'Audio Fades' serve as holding spots for all the presets I've created and make it easier to pull them back into use on this front page when needed.

One **big drawback** is that I haven't coded a way to auto-create a StreamDeck profile button as part of the preset saving script. That is something I'd like to add or at least a way to make it more simple to get the info about the saved preset into StreamDeck. (sigh...another thing on the To Do list.)

### Project Management
![PPRO-BASE](images/STREAMDECK-PROFILE-IMAGES/PROJECTS-BASE.png)