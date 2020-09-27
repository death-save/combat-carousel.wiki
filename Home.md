![Combat Carousel Logo](img/combat-carousel-fulllogo.png)    
*It's free to ride, but it might cost your life...*

# About
A Foundry VTT module to display CRPG-style Combatant cards in carousel-like format.

Combat Carousel is currently in `alpha` and is available to **DEATH SAVE** Patrons in the Crit Roller tier or higher. It will be available to all users once it reaches `beta` status (at an as-yet undetermined time).

[Release Video - YouTube](https://www.youtube.com/watch?v=tG1rKcG1Oa4)    
[Release Stream - Twitch](https://www.twitch.tv/videos/754023462?t=0h0m49s)

# Using the Module
The module is broken up into a number of components that reimagine the Foundry VTT Combat Tracker. Here's a brief description of each of them and their function, with a deeper dive available further down.

The first of these is the [Carousel](Carousel). This is the main component and the heart of Combat Carousel. The **Carousel** contains the **Combatant Cards** and **Combat Controls**.    
![Carousel](img/carousel.png)    

When you start out your **Carousel** will probably be collapsed and empty as shown below, unless you have an active combat `encounter` when you load the module.    
![Collapsed-Empty-Carousel](img/collapsed-empty-carousel.png)

The **multi-state icon** shows you the state of your **Combat Carousel**. The different states are outlined in [Multi State Icon](Multi-State-Icon).    
![Multi-state-Icon](img/multi-state-icon.png)

Each Combatant is represented by a [Combatant Card](Combatant-Card). By default **Combatant Cards** show the Combatant's **Actor Portrait/Token Image**, **Initiative**, and **Health Bar**.    
![Combatant Card](img/combatant-card.png)    

A `hovered` **Combatant Card** shows additional information: the **Token/Actor Name**, **Health Value**, any active **Combat Badges**, and the **Property Overlay** (if configured)    
![Combatant Card Hovered](img/combatant-card-hovered.png)    

You can control the flow of Combat using the **Combat Controls**. These controls allow you to move forwards and backwards through `turns` and `rounds`.    
![Combat Controls](img/combat-controls.png)    

The current `encounter` and `round` are shown in the **Encounter Info Overlay**    
![Encounter Info](img/encounter-info.png)    

Finally, you can set your desired [Overlay Properties](Property-Overlay-Config) in the config, which is accessed by right-clicking the **multi-state icon**. Each **Property Overlay** can be configured with a **Name**, **Value**, and an **Icon**. Only properties with a **Value** will be displayed on the **Combatant Card**    
![Property Overlay Config](img/property-overlay-config.png)    

That's it! If you want to dive deeper into the various components, check out the sections below.








## Attribution
- This module uses the SplideJS library to provide carousel functionality: https://splidejs.com/
- Carousel icon based on `Horse Carousel` icon by <a href="https://www.flaticon.com/authors/freepik" title="Freepik">Freepik</a> from https://www.flaticon.com/free-icon/horse-carousel_82324
- - `goblin-face`, `spiked-dragon`, `cowled` icons from https://game-icons.net
- "Combat Carousel" textmark uses the following fonts: 
- - `Capture It` by Magique Fonts https://www.dafont.com/capture-it.font 
- - `Budmo Jiggler` by Typodermic Fonts https://www.dafont.com/budmo.font?text=budmo