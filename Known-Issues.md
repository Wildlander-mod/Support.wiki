# Known Issues

This document will contain all of the known gameplay related issues. It excludes any graphical issues, EG Clipping textures. This document is updated as issues are verified/reproduced by staff or reported by multiple people. If you would like to see the entire list to date, you can use this Spreadsheet https://docs.google.com/spreadsheets/d/1nKzS_b-aPHgSQHRT42IZQC7uSx3tXFFA73f5THh1ypU/edit#gid=1619905529 

- [When will these be fixed?](#when-will-these-be-fixed)
- [Getting asked to restart for the economy on a new game. DiD players - please read.](#getting-asked-to-restart-for-the-economy-on-a-new-game-did-players---please-read)
- [Crashes](https://github.com/Wildlander-mod/Support/wiki/Crash-Help#crashing-while-playing)
- [M/O 2 issues](#mo-2-issues)
- [Launcher issues](https://github.com/Wildlander-mod/Support/wiki/Crash-Help#launcher-issues)
- [Character creation issues](#character-creation-issues)
- [When I equip my Lantern/Backpack I get a pouch/book/holder/carpet appearing at my feet](#when-i-equip-my-lanternbackpack-i-get-a-pouchbookholdercarpet-appearing-at-my-feet)
- [Lighting issues](#lighting-issues)
- [All forms of nighteye do not work. With ENB, no changes are made, without ENB whole screen goes blue.](#all-forms-of-nighteye-do-not-work-with-enb-no-changes-are-made-without-enb-whole-screen-goes-blue)
- [Gameplay Issues](#gameplay-issues)
- [Horse Issues](#horse-issues)
- [Quest Issues](#quest-issues)
  - [Cannot progress Companions](#cannot-progress-companions)
  - [Tolfdir will make his observations about the Orb, but Ancano will not interrupt the conversation.](#tolfdir-will-make-his-observations-about-the-orb-but-ancano-will-not-interrupt-the-conversation)
- [Mod Issues.](#mod-issues)
  - [Outlaw Refuges.](#outlaw-refuges)
  - [Heljarchen Farm](#heljarchen-farm)
  - [Properties Without Pestering](#properties-without-pestering)
  - [Wearable lanterns](#wearable-lanterns)
  - [Bathing](#bathing)
- [Immersion issues](#immersion-issues)
  - [NPC's](#npcs)
  - [Objects / Buildings](#objects--buildings)
  - [Sounds](#sounds)
  - [Followers](#followers)
  - [Crafting](#crafting)
- [Civil war](#civil-war)

---

# When will these be fixed?

There is a hotfix in the works to fix the major issues. Some of the more trivial issues will wait for the next build.

Some cannot be resolved by us and have been reported to the respective mod authors, and will need to wait for an update from them.

--- 
# Getting asked to restart for the economy on a new game. DiD players - please read.

This *isn't* a bug with the list. Skyrim does not handle you playing one character, returning to the menu and starting a second. This is because skyrim doesn't unload all of the previous games scripts and can cause severe issues with your new playthrough (hotkeys not working, broken economy, merchants with no gold, or even your character leveling up when they shouldn't be).

Everytime you want to start a new character, you should be closing and reopening skyrim in its entirety.

Please *DO NOT* report bugs relating to this topic as its a flaw with skyrim itself. There is nothing we can do to make this work!

---
# M/O 2 issues
1) reporting a form 43 plugin. We know - this'll be fixed in the hotfix
2) Reporting files in the overwrite - these are your crash logs
3) All the Npc overhauls are disabled - They are supposed to be - they are for dylan's use only - Hence "DEV RESOURCES" label.

---
# Character creation issues
1) Several of the presets have options you cannot remove, e.g. facepaint, scars.
2) You cannot start as a Werewolf or Vampire
3) Several racemenu options are mislabeled.
4) the Sculpting options does not make any changes.
5) You cannot start as a none-dragonborn
6) If you have missing 'Race' tab - this is because you started a new game during the same session as a existing save and is known to cause script issues. you should only ever create a new character in a "clean" skyrim session.
7) picking a caster class only gives 1 spell, not 2 as originally intended.                                                                                                                                                    

---
# When I equip my Lantern/Backpack I get a pouch/book/holder/carpet appearing at my feet

You can possibly solve it by either dropping and buying a new item OR by dropping your item and using console commands help "item" and Player.Additem <itemid> 1

---
# Lighting issues

**Lights are flickering on and off**

Most noticeable in Breezehome's basement and entrance to riverwood but can happen everywhere.

This is caused by Skyrim's engine limitation of 4 light sources in a 30ft radius of the player. When you move the cameria in a area with more than 4 light sources they alternate/cycle and turn on and off. This includes your torches and/or lantern.

There is nothing we can do to correct this, bug reports on this topic will be deleted.

---
# All forms of nighteye do not work. With ENB, no changes are made, without ENB whole screen goes blue.
   
   If using ENB this can be fixed by the following steps :-
   
   - Do all this with the launcher *open*
   - Inside of your downloaded mods folder you should have Rudy ENB CW Zangdar's Edit-39113-4-0-1613502340 
   - If you navigate inside that zip to here Rudy ENB CW Zangdar's Edit\Rudy ENB CW Zangdar's Edit  + Reshade\ADDONS\Night Eye Fix\Predator Vision mod\enbseries\
   - Copy those two files into your game-files\stock game\enb series folder
   - Also copy into game-files\launcher\ENB Presets\Preset you are playing\Enbseries

Please note: Nighteye is only a 5% improvement to night vision (this will be improved with next patch)

  
   Unfortunately I still don't have a fix for the No Shaders ENB option.
   
---
# Gameplay Issues
- The Drink/Refill hotkey (;) often unbinds itself. To fix this, go into the SunHelm MCM and rebind the key. (Press T to clear it, then ; to rebind it.)
- Using a controller on a lock is causing the camera to fluff up (apparently alt-tab fixes?)
- Heartwood Mill Door Misplaced after entering (Will be hotfixed)
- Dodge perk is not working as intended when a controller is attached to the PC
- Keybindings may not work on "non-US keyboard" - Specifically drink key. A list of where you can go to rebind the keys is here https://docs.google.com/spreadsheets/d/10Clm3z8O9R0TlVlHdoLYHQ6FeMQiB0MA6iUkazfaxFA/preview
- Faralda doesn't show up to allow you to join ( Workaround #1:  Stand on the bridge where Faralda is supposed to be, and type these two commands in the console: "prid  1C1A5" and "moveto player".  This will teleport her to you, and should initiate the acceptance test.  Workaround #2:  Type the following in the console to get past the acceptance test:  "setstage MG01 30".  You should only use that if you've met the minimum skill requirements for continuity reason)
- Stealth killmove Camera's are still being triggered.  
- Bookshelves can be used to duplicate items placed upon them
- ENB when raining at night looks overly bright.
- Asking a enchanter to recharge your weapon will take the gold, but not recharge.   

---
# Horse Issues
-  Randomly stop wearing barding
-  Die when you are inside of a dungeon and should not because they were not being attacked when you entered.
-  Disappear from your ownership altogether (only to reappear at the original location) - seems to affect only stolen horses
-  Start walking back to their stables instead of waiting (purchased horses)  
-  they have no mane :( 

---
# Quest Issues

If you are having a issue for a vanilla quest - please check https://en.uesp.net/wiki/Main_Page - there maybe a work around here.

- Several missives send you to characters who have scripted quests and cannot be completed unless you do their quests first.
- Missives send you to Cedric in Rorikstead (who is inaccessible) and the courier
- Hired muscle can send you to Cedric in Rorikstead (who is inaccessible) (His PRID is 6200418A. You can use this and moveto to bring him to you.>)
- I have "requiem for a better times" is stuck installing. This will not affect your gameplay - ignore it. (Will be hotfixed)
- Thieves guild not progressing despite meeting the requirements (Will be hotfixed)

---
## Cannot progress Companions

For ESF The requirements shown in the MCM do not reflect the requirements imported by dylan. 

### For the first quest
         1) Level 30 for 1 weapon skill
         2) Level 30 for 1 Armor Skill
         3) Minimum player level 10
         4) 10 radiants
         5) 1 Radiant for each circle member.
            A) Vilkas will not offer a quest until player is at least level 18. 
            B) To skip this requirement, turn ON 1 quest from each circle member exit MCM, Enter MCM then turn it back off.
            C) Do one more radiant after this and if you have met the requirements, proving honor should start
         6) Been a companions member for 10 or more days (unconfirmed - reported by users that this is a requirement).

### for second quest
         1) Level 50 for 1 weapon skill
         2) Level 50 for 1 Armor Skill
         3) Minimum player level 20
         4) 20 radiants
         5) 1 Radiant for each circle member.
         6) 20 days passed since First quest
---
   
## Tolfdir will make his observations about the Orb, but Ancano will not interrupt the conversation. 
   
   This is intended. Not so fast mages guild has been added to intentionally delay proceeding to the next phase of the questline to give the player time to improve in skill before tackling labyrinthian which is "end game" content.  After 8 days the Psijic monk will have arrived and if you enter the Hall of Elements Ancano will be looking for you. The quest will proceed from there.

---
# Mod Issues.

## Outlaw Refuges. 
- Fences don't spawn as intended unless you create and load a save while inside the refuge
- The stores contain static items which can't be stolen
- Several beds have owned markers
- Several objects (e.g. training dummies) are not interactable and should be

## Heljarchen Farm
- was removed at last minute as we were unable to correct the bugs within.

## Properties Without Pestering
- Hjerim is not available for purchase after completing "blood on the ice" until you are Thane.
- Honeyside pricing is incorrect.
- You need to be carrying the full price of the house(before 'thane' deductions), even after completing the 'thane' quest (E.G if a house costs 35,000 before deductions, this is how much gold you need to be carrying, even though the house now only costs 20,000)

## Wearable lanterns
This mod is "touchy" in SE and breaks easily. 

1) You cannot turn on and off the light using the "L" hotkey

Workaround 1) Drop Lantern, then pick it back up.
   
Workaround 2) use the MCM to change its slot to 46(cloak slot), equip the lantern, reequip your cloak, then change the lanterns slot back to 56.

2) You spawn a Carpet/Cookpot/Backpack instead of a light when using the "L" hotkey.

Workaround:  Drop the lantern and console yourself a new one then Follow the procedure for issue 1.

## Bathing
If bathing in very cold water, it can kill you before the animation finishes. 

Work around: don't take a bath in cold water ;)

---

# Immersion issues

## NPC's
1) Several NPC's are sleeping in unrealistic places. (e.g. Orphans are found sleeping on the ground, in Windhelm in the middle of a snowstorm not near a fire)
2) Gerda has incorrect voice for appearance.
3) Guards don't always use torches at night - and yet have perfect eyesight.
4) Companion NPC's have missing voice dialog.
5) Some vendors don't show a inventory/show limited inventory when you open them for the first time.
6) Wylandriah doesn't train Enchanting until after her quest
7) Some NPC's like idling inside of bushes or sitting on invisible chairs.
8) Milking a cow doesn't require a empty bottle and should.
9) There is a stubborn pig in windhelm which likes being in the way
10) The fell pony that is encountered by the smuggler's cave west of Whiterun, Frost and Lady Alfsigr  either does not equip any saddle given, or the saddle is invisible. 
11) Farkas and Aela go invisible in werewolf form (So does Sinding and all other werewolves).  
12) Dawnstar carriage driver apparently thinks that standing inside his carriage, instead of sitting on the seat is a great place to stand (his horse is disconnected too)  
13) Sybille Stentor apparently doesn't realise the sun is fatal to vampires, and likes to go for afternoon stroll up to Castle Dour   
14) Muiri in Markarth has purple hair.
15) Karita in the Windpeak Inn in Dawnstar has a NSFW issue with her model. Her nipple can be seen with her default outfit.
16) Lord Harkon goes invisible in Vampire lord form.
   
## Objects / Buildings

1) Several wells are missing bucket activators
2) Imperial Alehouse in Solitude is locked
3) Several Barrels, Chests, Woodpiles and Herbs don't have ownership and should
4) Wooden chopping blocks - Wood doesn't align correctly on the block.
5) Training Dummies outside Whiterun (on the battlements) cannot be interacted with
6) Rain effects on trees give off a blue glow.
7) Aela's shield can be purchased before joining the companions and Vilkas's sword can be sold.
8) Breezehome upon purchase has loot in the safe's. In addition the fire is located in the wrong place.
9) The woodcutters axe in is invisible when equipped (Male Character)

## Sounds
1) Insect noise is overly loud.
2) Some interiors have ghost children playing sound effect.
3) Female Hungry/thirsty/sleep sounds play occasionally on male characters who have been gender switched

## Followers
1) If a follower is marked as a sheogorath worshipper, they don't attack they throw cheese.  go FLP MCM menu Then change the religion for sheogorath to -2 for whichever follower is lobbing them.
2) Delphine cannot accept followers to join the blades - Current work around is to console skip the quest setstage FreeformSkyhavenTempleA 40
   
## Crafting
1) Crating some items say require forge - when you are already using one.
2) Some crafting recipes requiring bottled water don't work. (Will be hotfixed)
3) Using the crafting "empty bottle" creates an empty bottle object you cannot fill (Will be hotfixed)
3) The Crafting menu is overly cluttered, especially at later levels of smithing.
5) Orcish Blacksmithing perk requires Morrowind Smithing instead of other way around.
6) Ebony smithing and draconic smithing perks affecting tempering of other materials.
7) Eorland performs temper upgrades 10 times cheaper than intended
8) Alchemists stock have too many reagents 
   
   
----

# Civil war
- It exists. 
- Its full of vanilla bugs.
- Several immersion breaking issues during battle for Whiterun (Vendors in market are trying to make a living, The carriage driver be vibing as explosions happen all around him)
- Lights within Korvanjund Hall beyond the sealed door are lit (should be dark)

If you are having a issue for a civil war quest - please check https://en.uesp.net/wiki/Main_Page - there maybe a work around here.

