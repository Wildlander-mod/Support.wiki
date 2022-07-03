### If you're here just to find out how to turn off displaying favorited equipment and do not wish to use the mod.
Ctrl+Backspace to open the menu > Tools > Settings > Displays > Player Gear Toggle Keys > Make a hotkey w/ or w/o a modifier and you can turn that feature on/off as you like.

***

<p align="center">
  <img 
       src="https://user-images.githubusercontent.com/88904551/177013810-de557110-fa5c-449f-bf6e-1f690a82bb03.png"
  >
</p>

<p align="center">Immersive Equipment Display, or IED for short, is a fantastic mod that allows you to display almost anything you can think of on your character. Weapons, potions, scrolls, and more can be displayed.</p>

<p align="center">Unlike similar mods such as AllGUD, IED doesn't mess with mass, equipping and unequipping items as the moment dictates and risking any mass-related scripts to have a stroke.</p>

<p align="center">IED places a 3D model of the item in question to display, with options available to show, change, and hide under various circumstances.</p>

<p align="center">The purpose of this guide isn't to explore every option the mod has, it is instead meant to give you an understanding of how to display and position various items on your character as you see fit.</p>

<p align="center">If I don't go over an option or a menu, assume that it isn't needed for the vast majority of users, if I don't know what an option does I will mention so where appropriate.</p>

<p align="center">As I learn more about this mod I will endeavor to update the guide appropriately. Currently there aren't any in-depth guides available that go over everything, so the *vast* majority of this guide is me exploring it.</p>

<p align="center">Think I've missed something or gotten it wrong? Please tag me @3DJutsu in Discord and lemme know what needs fixed or added!</p>

***

## THE GUIDE

<details>
<summary>FAQ</summary>
<br>

***
> Are there preset available to save time on setup?
* There are, actually, but until customization is opened installing a preset will void your access to official support unless you can replicate the issue on an unmodified Wildlander list. When customization opens I plan to update the guide with presets and more!
***
> More?
* Yes! There's a number of additional mods that play into IED and combined they're really cool! Can't wait to show you. =]
***
> Why isn't item XYZ upgrading based on my inventory?
* When setting your list of additional item models to draw on, you've either missed a model or you've goofed the priority of the model you're after.
***
> Why can't I locate Two-Handed Hammers in the filters?
* They fall under the Two-Handed Axe filter for some reason.
***
> Why is my Weapon jumping around when I equip it? It won't stay where I want it to!
* You edited it through View>Equipment instead of View>Gear Positioning. Editing through the former only affects the display, use the latter to affect the actual equipment.
***
> Why don't the animations match up?
* Because to do so requires FNIS, and we use Nemesis which seems to be incompatible for whatever reason. Many matching animations can be assigned in XPMSE, so if you edit the position of any given display in IED with a node available in XPMSE remember to set it in there as well. Otherwise your back-worn sword will still be drawn from your hips! 
***
> The MCM won't open up!
* As many people possess a non-standard keyboard, it's (usually) the key between [=] and [Insert]

![image](https://user-images.githubusercontent.com/88904551/177057693-0332bb42-8786-4d0b-8462-c3861b02e645.png)
***
</details>

<details>
<summary>MCM</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177034722-6c6598de-7e04-4b86-a89a-885d091e8b3f.png)

IED doesn't have a traditional MCM. Instead it possesses its own in-game menu that is shown with L-Ctrl+Backspace, allowing you to see your changes in real-time.

For those with a different keyboard, you're looking for this.

![image](https://user-images.githubusercontent.com/88904551/177057728-797b1e9e-558d-4e73-bb96-331cd44a5e3f.png)

Even though many of the settings have an accompanying [?] to inform you of its purpose, I still advise against messing with any of them unless you're certain you know what you're doing and are willing to accept the consequences thereof. 

You have been warned! [*cue spooky echo*]

[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>

<details>
<summary>VIEW</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177027447-36896d7d-a4f1-4f6b-a7eb-beb1165ba4a8.png)
![image](https://user-images.githubusercontent.com/88904551/177027401-5a5a019e-b71f-4365-97ff-2a3a7fa1c413.png)
![image](https://user-images.githubusercontent.com/88904551/177028004-12c646c1-c70b-422d-a7c6-6d695d1c7ed1.png)

Displays the tabs and filters for:
* Equipment - *Weapons and Shields.*
* Custom - *Anything else you want to display. You will have to make these yourself.*
* Gear Positioning - *Use this option to modify items that are equipped AND displayed. If you don't modify equipment with this option, they'll go to their default position when equipped. If you want to just modify displays then use View>Equipment. But doing so will bounce any item you equip back to its default position.*

[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>

<details>
<summary>TOOLS</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177028430-d3188847-71e6-4f7d-a8d6-1f831604dff4.png)
![image](https://user-images.githubusercontent.com/88904551/177029612-73c03af2-bad2-4297-84e7-1192948ebd15.png)

The only two tools the average user will need to worry about using are:
* Preset Editor - *Modify the values of Presets in terms of Equipment or Custom items.*
* Settings - *Alter various mod settings here such as various UI elements.*

![image](https://user-images.githubusercontent.com/88904551/177030436-eb8e9795-62c7-451d-8881-c3f6df112e1f.png)

Of which, the only two you need to mess with are Displays and UI.

![image](https://user-images.githubusercontent.com/88904551/177029627-0638d639-d356-4373-9a5b-45798390073c.png)
 
* Keep equipped items loaded - *Essentially hides a displayed items 3D model instead of unloading it, preventing any potential issues that result from asset loading when switching between items. Uses more memory.*
* Keep player gear loaded when toggled off - *The same as above, but used with toggling the entire display on/off.*
* Player gear toggle keys - *Hotkey (with or w/o modifier) to turn the entire display on/off. Perhaps to take screenshots without a small platoons worth of gear on your back?*
* Disable NPC equipment displays - *Toggles what it says.*
* Remove favorited restriction - *With this checked, if it's in your inventory, it gets displayed.*

![image](https://user-images.githubusercontent.com/88904551/177029638-58e8a408-9ed8-4966-909e-7061c61df064.png)

* Style - *Color-scheme of the MCM. Do yourself a favor and don't select light unless you want to bleed from your eyeballs!*
* Alpha - *Controls transparency of the entire MCM.*
* BG Alpha - *Controls transparency of the MCM but not text.*
* Close on Esc - *Does exactly what is says.*
* Enable Restrictions - *Prevents the menu from opening during certain situations.*
* Control Lock - *Effectively locks out most of the controls, deselecting this will enable you to move around and operate the camera as normal.*
* Freeze Time - *Stops time when the menu is open, handy if you don't want to be snuck up on or want days passing while you readjust your gear.*
* Select Crosshair Actor - *Automatically selects the actor/npc/race in your crosshairs.*

[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>

<details>
<summary>TABS</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177023953-8d499d05-d921-418d-9df0-ae353f2960e1.png)

Near the top there are four different tabs, these will determine what you're altering the look of and are as follows:
* Global - *Affects all actors, split between PCs and NPCs.*
* Actor - *Affects a specific NPC (i.e. Rinina, the Imperial Soldier).*
* NPC - *Affects a general 'class' of NPCs (i.e. Imperial Soldiers).*
* Race - *Affects all members of the given race.*

Under each tab are a few options:
* Male - *Affects only male members of the chosen tab.*
* Female - *Affects only female members of the chosen tab*
* Sync - *Affects both male* and *female members of the chosen tab but only when directly editing a value.*
* Propagate to Overrides - *Propagate changes to equipment overrides, but only when directly editing a value (still trying to figure out what this means).*

![image](https://user-images.githubusercontent.com/88904551/177023945-84f80828-5789-4a18-b5ae-3715f9e79f1a.png)

Within each of those is a Preset drop menu:
* Preset drop menu - *Select your desired preset from here.*
* Save - *Save the current settings to the selected preset.*
* Merge - *Merge your current settings into the selected preset.*
* Apply - *Apply the selected preset, altering the current settings.*
* New - *Create a new preset based on the current settings.*

![image](https://user-images.githubusercontent.com/88904551/177030954-2ee2a70b-25b8-4775-a485-c53a5839ebc3.png)

Finally, we have the filters. Which show the various items you can alter for all the above.

[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>

<details>
<summary>EQUIPMENT</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177056173-be5c779f-e6e7-4322-814c-5e812ec387d1.png)

This section will cover displaying equipment, more specifically weapons and shields. Do note that you have a limited number of slots to modify, only one of each weapon can be displayed at a time, with off-hand variants where allowed. 

To begin navigate to View>Gear Positioning, from here you will select the item in question that you want to modify. For this example we'll reposition a 1H sword and dagger combo.

![image](https://user-images.githubusercontent.com/88904551/177055770-2ef38259-97cc-4056-8bbf-26d50c56b9ed.png)

Let's begin with the sword. Select "Sword Back".

![image](https://user-images.githubusercontent.com/88904551/177055802-2b1b0fcb-e36e-4f86-a38f-49a858ea9592.png)

Now since we're working with an off-hand Dagger, use the Dagger Left drop tab and select "Dagger Back Hip Left".

Looks kinda silly unsheathing weapons from our hips of their on our back, right? Let's fix that. 

Esc > Mod Configuration > XPMSE > Styles

Set Sword Style to "Sword on Back" and Dagger Style (Left) to "Dagger on Back Hip". Remember to apply this to the Player drop tabs, and use the NPC drop tabs when applying them to NPCs (note that ALL NPCs will use these animations, regardless of what you have their individuals weapons set to in IED.

Do remember though that not all IED Nodes have XPMSE Animations and not all animations have nodes. Set them where appropriate and available.

Below are before and after setting the same placement for each weapon the same in both IED and XPMSE, a noticeable and immersive difference. 

![image](https://user-images.githubusercontent.com/88904551/177056216-3e54874b-2c78-4761-946e-b75c79b3c0c3.png)
![image](https://user-images.githubusercontent.com/88904551/177056242-32889a02-14b2-4d93-8c37-75a8103c5914.png)

Ta-da! Easy, right? 

[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>

<details>
<summary>CUSTOM</summary>
<br>

![image](https://user-images.githubusercontent.com/88904551/177057321-652ef8c5-5f5f-4e87-997d-0d93efb2a2fb.png)


[top](https://github.com/Wildlander-mod/Support/wiki/Immersive-Equipment-Display#the-guide)
***
</details>