### Bug

[WL-1251](https://ultimateskyrim.atlassian.net/browse/WL-1251) Dawn of skyrim NPC "Nilera" sells a Daedra heart every refresh

**Solution**: Removed Heart from merchant chest.

[WL-1250](https://ultimateskyrim.atlassian.net/browse/WL-1250) Illusion upkeep spells

**Solution**: Corrected perks which were incorrectly inflating the upkeep costs

[WL-1246](https://ultimateskyrim.atlassian.net/browse/WL-1246) Quest Waking nightmare - when on step release the miasma  - And your pretending yto be casimir - you can see your player's body in front of camera \(video attached\)

**Solution**:

[WL-1244](https://ultimateskyrim.atlassian.net/browse/WL-1244) \[Smithing Exploit\] Mammoth tusk breakdown

**Solution**: Added NoCraftingExperience to all Ingredients crafted by Wildlander, and changed nordic amulet/necklace recipes to use a small animal bone instead of bonemeal

[WL-1242](https://ultimateskyrim.atlassian.net/browse/WL-1242) Brynwolf in Thieves guild gear is "Armless"

**Solution**: prevent Thieves guide members equipping cold weather gear

[WL-1236](https://ultimateskyrim.atlassian.net/browse/WL-1236) Mudcrabs/Chaarus have bones - real crabs have a exoskeleton so shouldnt give bones

**Solution**: Removed Bones from the loot lists

[WL-1233](https://ultimateskyrim.atlassian.net/browse/WL-1233) Traps at Rundil's alter \(winterhold\) are more or less completely invisible

**Solution**:

[WL-1230](https://ultimateskyrim.atlassian.net/browse/WL-1230) Wooden chests and wooden barrels are inequal in weight

**Solution**: Both items now have same weight

[WL-1229](https://ultimateskyrim.atlassian.net/browse/WL-1229) Spider webs are generally too bright and white, despite being edited by Spider Webs and Particles for ENB

**Solution**: Edited their textures to be a little darker, though they are still a bit bright maybe

[WL-1219](https://ultimateskyrim.atlassian.net/browse/WL-1219) MCM Suggestions

**Solution**: Set Requiem and Skald’s Mail so that smithing books are non mandatory, and the courier will still deliver important letters. I also nerfed Hunterborn’s Bounty bonus by 75%

[WL-1215](https://ultimateskyrim.atlassian.net/browse/WL-1215) Beitild "Beitild" \[NPC\_:00013612\] cannot be killed for dark brotherhood quest 

**Solution**: Added No flee keyword to this NPC \(and to ebony warrior\)

[WL-1213](https://ultimateskyrim.atlassian.net/browse/WL-1213) Further crafting fixes

**Solution**: Added Breakdown recipes for Backpacks, Daedric armor, Dawnguard armor and several horse Saddles which were missing one

[WL-1204](https://ultimateskyrim.atlassian.net/browse/WL-1204) Adding a new item to favourites isnt removing from the breakdown menu when using a keyboard \+ controller \(and using the F kley\)

**Solution**: Script for breakdown menu was only refreshing favorites when using the key from controller. This has been corrected,

[WL-1195](https://ultimateskyrim.atlassian.net/browse/WL-1195) Solitude Outlaw Refuge chef was not selling any food items \(despite buying them\)

**Solution**: For whatever reason, having his buy/sell list set to VendorItemsInnkeeper was not populating his inventory \(maybe because he didn’t belong to the innkeeper faction?\) In any case, selecting a different vendor list allowing food seems to have done the job

[WL-1193](https://ultimateskyrim.atlassian.net/browse/WL-1193) Whiterun Guards still say the player has "the jarl's confidence", despite the player being a fresh char

**Solution**: The vanilla guard dialogue responsible was overwritten by Guard Dialogue Overhaul. I reset it to vanilla/USSEP, and adjusted the conditions to check for whiterun thaneship \(Favor253 quest == stage 20\)

[WL-1189](https://ultimateskyrim.atlassian.net/browse/WL-1189) Flame Powder unavailable to craft

**Solution**: Removed the reference to the smelter in the perk description.

[WL-1188](https://ultimateskyrim.atlassian.net/browse/WL-1188) Missing Breakdown recipes.

**Solution**: Added breakdown recipes for Cloaks and fur hoods.

[WL-1187](https://ultimateskyrim.atlassian.net/browse/WL-1187) Marksman perks reference Expertise in the description which doesn't actually exist.

**Solution**:  Perk Description corrected

[WL-1184](https://ultimateskyrim.atlassian.net/browse/WL-1184) Crafting a Stack of items grants the same XP as crafting a single item

**Solution**: XP script corrected to multiply the XP by number crafted.

[WL-1183](https://ultimateskyrim.atlassian.net/browse/WL-1183) XPMSSE still generates a bunch of suspended errored stacks

**Solution**: Script fix applied to prevent these errors.

[WL-1181](https://ultimateskyrim.atlassian.net/browse/WL-1181) Male skin textures are too shiny

**Solution**: Made less Shiny

[WL-1180](https://ultimateskyrim.atlassian.net/browse/WL-1180) Summoned Dremora are susceptible to fear fleeing

**Solution**: Added No flee Keyword

[WL-1176](https://ultimateskyrim.atlassian.net/browse/WL-1176) Armor\_LinenMonkBootsBlack\_Breakdown \[COBJ:FE023A6D\] Not working

**Solution**: Corrected erroneous Archmage boots entries in the conditions to be able to break down this item.

[WL-1175](https://ultimateskyrim.atlassian.net/browse/WL-1175) Random CTD in solitude SkyrimSE.exe\+9C2DCF
**Solution**:

[WL-1173](https://ultimateskyrim.atlassian.net/browse/WL-1173) Crafting lockpicks \(need just first Smithing and first Lockpicking perks\) grants a LOT of exp for virtually zero gold investment; iron frags are cheap! Probably needs reworking.

Solution: The bulk Lockpick \(10\) recipe used a token that for some reason was causing double XP gain. Edited the recipe to simply produce 10 standard lockpick misc items.

Also reduced the value of lockpicks to 5 and edited their recipes to require 2 fragments, so they give less overpowered crafting XP

[WL-1170](https://ultimateskyrim.atlassian.net/browse/WL-1170) Add smelter to winterhold - Somewhere in this area

**Solution**: Added smelter next to the crafting area at the rear of Birna’s oddments.

[WL-1169](https://ultimateskyrim.atlassian.net/browse/WL-1169) \[Quest\] Sinding has a speechcraft “hand over your variables” line when you tell him hircine says he needs to die, and he responds so be it”

**Solution:** Exempted WerewolfBeastRace from Immersive Speechcraft mechanics.

[WL-1168](https://ultimateskyrim.atlassian.net/browse/WL-1168) Turning the lantern on, then storing it in a chest doesnt turn it off, nor will it let you turn it off with the L key

**Solution:** Reworked the lantern code. The light will turn off automatically if you remove the lantern, and have no lanterns left in your inventory.

[WL-1167](https://ultimateskyrim.atlassian.net/browse/WL-1167) Followers aren't using player crafted healing potions

**Solution**: Added suggested mod NPC's Use Potions

[WL-1166](https://ultimateskyrim.atlassian.net/browse/WL-1166) Riding in 1st person - Jumped off a cliff, My horse despawned on death.

**Solution**: Removed deleteonunload keyword from horse clone records.

[WL-1164](https://ultimateskyrim.atlassian.net/browse/WL-1164) \[Quest\] Barbas gets stuck on a tree just outside of Falkreath and cant progress the quest

**Solution:** Moved the offending tree off the road onto the nearby grass.

[WL-1163](https://ultimateskyrim.atlassian.net/browse/WL-1163) Toolkits missing breakdown recipes

**Solution:** Added breakdown recipes for all toolkits. Steel for ones requiring steel, coal and kindling for the wooden ones

[WL-1161](https://ultimateskyrim.atlassian.net/browse/WL-1161) Master locked safe in Markarth isn't marked as owned

**Solution:** Assigned ownership to TownMarkarthFaction

[WL-1159](https://ultimateskyrim.atlassian.net/browse/WL-1159) Random fire in the middle of Proudspire manor

**Solution:** Embers XD was overwriting proudspiremanortnf for this reference. Forwarded the latter as intended

[WL-1158](https://ultimateskyrim.atlassian.net/browse/WL-1158)  bulk recipes for fragments to ingots

Solution: Added bulk recipes for 5 and 10 ingots

[WL-1153](https://ultimateskyrim.atlassian.net/browse/WL-1153) Breakdown menu has two recipes to craft “disabled” weapons

Solution: Removed Recipes

[WL-1149](https://ultimateskyrim.atlassian.net/browse/WL-1149) Thieves guild - Training chests contain loot

**Solution:** Created non-loot, non-respawning versions of the chests and also included the linked script fix mod so that chest relock seconds after being opened. 

[WL-1146](https://ultimateskyrim.atlassian.net/browse/WL-1146) Cutpurse perk effects does not match description  REQ\_Pickpocket\_Cutpurse "Cutpurse" \[PERK:00058202\]

**Solution:** Changed text to indicate 100%

[WL-1145](https://ultimateskyrim.atlassian.net/browse/WL-1145) All of the horses at the Dawnstar/Morthal/Dragonbridge Stables are free

**Solution:** Changed ownership of horses to town factions.

[WL-1142](https://ultimateskyrim.atlassian.net/browse/WL-1142) \[Icle marker\] NPC hammering on fresh air!

**Solution:** Moved Idle marker to correct location

[WL-1141](https://ultimateskyrim.atlassian.net/browse/WL-1141) Leather strips & dark leather - Recipes only available via player crafting - not on  work stations

**Solution:** Added Recipes to the Tanning rack object.

[WL-1136](https://ultimateskyrim.atlassian.net/browse/WL-1136) roast meat keybind when standing next to a campfire is empty, but player crafting has meat recipes.

**Solution:** Disabled Roast meat keybind - Functionality has been folded into player crafting.

[WL-1134](https://ultimateskyrim.atlassian.net/browse/WL-1134) Track abilility in game is disabled, so why does Bone Amulet of the Full Moon crafting recipe still exist

**Solution:**  Bone Amulet of the Full Moon crafting recipe disabled

[WL-1132](https://ultimateskyrim.atlassian.net/browse/WL-1132) Borgakh the Steel Heart - Cannot recruit even with 100 speech as a none orc.

**Solution:**  Corrected her recruitment checks.

[WL-1131](https://ultimateskyrim.atlassian.net/browse/WL-1131) Enchant Lvl 100 does work, but only at 55% instead of 75% magnitude

**Solution:**  Increased effect to 75% magnitude as described in the perk

[WL-1130](https://ultimateskyrim.atlassian.net/browse/WL-1130) Player crafting bug - When near a heatsource, can only use chef toolkit. Survival is greyed out.

**Solution:**  Enchanting via honed metal wasn't correctly resetting the flag, So player crafting believed the player was talking to a blacksmith

[WL-1112](https://ultimateskyrim.atlassian.net/browse/WL-1112) using alt\+tab causes weird 3rd person behaviour

**Solution:**  Moved Duel Wield Parry from Alt to Control. 

[WL-1111](https://ultimateskyrim.atlassian.net/browse/WL-1111) Going into console shows a unknown variable error

**Solution:**  Removed variable from setup script.

[WL-1110](https://ultimateskyrim.atlassian.net/browse/WL-1110) NPC Overhauls. \(Madesi, Keevara, Cicero, Veezara, Nenya\)

**Solution:** Adjusted all mentioned NPC’s to be better fitting.  

[WL-1108](https://ultimateskyrim.atlassian.net/browse/WL-1108) CTD - running from riverwood to whiterun - foggy weather - SkyrimSE.exe\+C2A5F3

**Solution:** Still not entirely sure about the cause of this one, so I’m trying a nuclear solution where I revert the weather record entirely back to Update.esm \(versus the CW edits\).

[WL-1107](https://ultimateskyrim.atlassian.net/browse/WL-1107) Tools - vendor purchase

**Solution:**

* Added Alchemist’s Toolkit to VendorGoldApothecary list
* Added Chef’s Tools to VendorGoldInn
* Added 5 counts of the 75% chance toolkit list to VendorGoldMisc

[WL-1106](https://ultimateskyrim.atlassian.net/browse/WL-1106) Dual wield weapons - off hand invisible

**Solution:** Added Simple Dual Sheath.

[WL-1105](https://ultimateskyrim.atlassian.net/browse/WL-1105) Bashing with torches gives destruction exp

**Solution:** This is no longer an issue, now that you cannot attack dummies directly to gain experience.

[WL-1104](https://ultimateskyrim.atlassian.net/browse/WL-1104) Missing recipe - Lantern oil A1247D91

**Solution:** Added Crafting recipes for this item

[WL-1103](https://ultimateskyrim.atlassian.net/browse/WL-1103) Starting as a nightblade - no tooltip for other toolkits shown in forge

**Solution:** Added missing forge recipes for toolkits. They will now be craftable at the forge as well.

[WL-1102](https://ultimateskyrim.atlassian.net/browse/WL-1102) Started as a Nightblade - Gave me 9 perks to spend!

**Solution:** 

[WL-1101](https://ultimateskyrim.atlassian.net/browse/WL-1101) Using f10 to start as a vampire in Karthwasden trigger a crash on spawn SkyrimSE.exe\+7BEC84

**Solution:** Moved Spawn point away from the scripted event which was triggering the crash.

[WL-1100](https://ultimateskyrim.atlassian.net/browse/WL-1100) Nemesis Unlimited Behavior Engine - crashes on engine update

**Solution:**  This could be related to antivirus / windows defender, as I have to disable my windows defender every time I want to run any of the patchers. We should include a note about this in any customization resources

[WL-1099](https://ultimateskyrim.atlassian.net/browse/WL-1099) FAL Skin Shaved Version for Female SE - does weirdness with the left ear

**Solution:** Hid the FAL normal map for female head, and allowed Cyb’s to take precedence. This appears to have worked with no issue - somewhat surprising, since the normals were technically generated from different textures and maybe even different meshes.

[WL-1098](https://ultimateskyrim.atlassian.net/browse/WL-1098) Firepit in moorside Inn not recognized for food cooking as "nearby flame"

**Solution:** Added Embers XD proprietary static records to the campfire fire detection formID list

[WL-1097](https://ultimateskyrim.atlassian.net/browse/WL-1097) Healing Poultice Recipe incorrect \(item 8141d2CD\)

**Solution:** Swapped in custom written copy with accurate instructions, materials, and requirements

[WL-1094](https://ultimateskyrim.atlassian.net/browse/WL-1094) Hunters still have various callouts when attacking animals

**Solution:** I covered many of the uncovered attack dialogues \(listed in dialogue topic `00013ee3`\) with a condition to not attack if the actor has the animal keyword.

[WL-1092](https://ultimateskyrim.atlassian.net/browse/WL-1092) J's bugfixes

**Solution:** Various script fixes to prevent papyrus errors.

[WL-1091](https://ultimateskyrim.atlassian.net/browse/WL-1091) Steel buckle - crafting recipe exists, but nothing can be made with them!

**Solution:** Disabled recipe

[WL-1085](https://ultimateskyrim.atlassian.net/browse/WL-1085) Dawn of Skyrim skooma merchants do not actually sell skooma / don't have a faction & chest associated \(with the likely exception of "Ferrum" in Riften

**Solution:** These vendors were drawing from the VendorListApothecary, but that vendor list no longer accepts skooma/drugs because of Requiem’s addition of the BlackMarket keyword.

I created a separate vendor list for Skooma dealers \(VendorItemsSkoomaDealer\) that includes the black market keyword, and assigned this new vendor list to the InconNPC’s dealers.

[WL-1078](https://ultimateskyrim.atlassian.net/browse/WL-1078) Looking at some fires drop the fps hard. \(about -120 FPS for me\)

**Solution:**  Adjusted ENB Settings.

[WL-1076](https://ultimateskyrim.atlassian.net/browse/WL-1076) Armor material keywords need reverting to vanilla for Item Degradation's ini to process correctly.

**Solution:** Reverted all vanilla armor material keywords to their og EDID’s \(all DLC’s \+ update as well\)

[WL-1075](https://ultimateskyrim.atlassian.net/browse/WL-1075) \[Quest\] Rebuilding the Blades cannot be completed.

**Solution:** The recruitment dialogue never appears because its conditions are looking for PlayerFollowerCount to be equal or greater to 1, and that global is never adjusted by FLP.

Instead, I swapped this condition to check if the questalias \(should be the follower\) belongs to the Current Follower Faction, which they should.

[WL-1074](https://ultimateskyrim.atlassian.net/browse/WL-1074) ENB wetness and night eye

**Solution for wetness:** Disabled cubemap, adjusted fresnel fences as instructed. Nighteye corrected via installing the correct files.

[WL-1072](https://ultimateskyrim.atlassian.net/browse/WL-1072) Dawnguard questline does not continue after refusing Harkon and returning to fort dawnguard

**Unable to Correct.** According to the info at [this UESP link, ](https://en.uesp.net/wiki/Skyrim:Bloodline)the conclusion of the Bloodline quest sometimes bugs and does not properly start A New Order. This issue did not occur for me.

If it does occur, it seems simple enough to advance the quest stages mentioned in the description.

[WL-1069](https://ultimateskyrim.atlassian.net/browse/WL-1069) Dwarven Masterful Light Crossbow's cannot be tempered - even with all perks "you dont know how to improve this yet" Despite it appearing on the grindstone

**Solution:** Removed the keyword preventing the temper of enchanted light crossbows.

[WL-1051](https://ultimateskyrim.atlassian.net/browse/WL-1051) Blacksmiths will not improve Nordic Armor

**Solution:** Distributed Nordic Smithing perk to a bunch of blacksmiths throughout the world. Mostly nords, and blacksmiths whose skill would qualify them.

[WL-1036](https://ultimateskyrim.atlassian.net/browse/WL-1036) Malyn Varyn \(Azura's Star warlock\) is too far away upon entering the cell, creating a scenario where the player becomes dialogue locked while enemies are attacking

**Solution:** Moved his reference marker even closer to the player spawn marker. This is a weird one - we patched it in response to Just Wildy not encountering Malyn until much further into the cell, but there’s no explanation as to why Malyn was not on his original marker, as its location is not edited.

In any case, moved it closer to be surer the situation will not happen.

[WL-1034](https://ultimateskyrim.atlassian.net/browse/WL-1034) Frostfall messages are annoying, there's too many

**Solution:** Nullified a lot of Frostfall’s generic status updates. Will see if more crop up during gameplay that require fixing

[WL-1032](https://ultimateskyrim.atlassian.net/browse/WL-1032) Immersive Speech/Dialogue affects children

**Interim solution:** Added `ischild == 0` conditions on Immersive Speechcraft dialogue topics and quest. In the future, would be cool if this were doable via vaSynth or whatevs.

[WL-1030](https://ultimateskyrim.atlassian.net/browse/WL-1030) Innkeepers keep repeating their "greeting" dialogue; doubly annoying when re-entering the cell from a bath, or card game

**Solution:** Created custom script `WL_TavernGreetingsPreventer` that updates a global for each of the 10 tavern greetings. I also added a global condition to the dialogues. This prevents the dialogues from playing more than once per character.

[WL-1023](https://ultimateskyrim.atlassian.net/browse/WL-1023) Bow-bashing dummies gains Marksman experience

**Solution:** This is no longer an issue, now that you cannot attack dummies directly to gain experience.

[WL-1022](https://ultimateskyrim.atlassian.net/browse/WL-1022) The level 100 enchanting perk text is confusing users

**Solution:** Changed text to highlight that the player receives a USABLE POWER

[WL-1019](https://ultimateskyrim.atlassian.net/browse/WL-1019) Medium/Low/Potato ini's need tweaking for shadows, rain occlusion

**Solution:** changed Precipitation Occlusion setting to 1 in all SkyrimPrefs ini’s.

[WL-1014](https://ultimateskyrim.atlassian.net/browse/WL-1014) The Two Handed Master perk: Mighty Strike says in it's description it provides Expertise \(instead of AP\) ans not only that, but it doesn't provide any Armor Penetration at all ,tested several times

**Solution:** Changed the copy to read \[Damage x1.25\]

[WL-1012](https://ultimateskyrim.atlassian.net/browse/WL-1012) \[Crafting\] Fragments cannot be turned into Ingots using honed metal

**Solution:** I believe this was related to the globals problem in the honed metal script \(can’t find the linked issue, but Lizzy found it when enchanting or selecting a different service besides straight crafting\). I was not able to reproduce this issue after the fix, so hopefully that is the case.

[WL-1008](https://ultimateskyrim.atlassian.net/browse/WL-1008) \[PWP\] Unable to purchase Hjerim

**Solution:** Dialog conditions for No Favor relationship rank were >=2 instead of <2.

[WL-1007](https://ultimateskyrim.atlassian.net/browse/WL-1007) \[PWP\] Incorrect Honeyside Cost

**Solution:** Honeyside \(Riften\) No Favor cost is 18750. This is the Breezehome \(Whiterun\) Favor cost. Likely the dialogue condition is checking against the wrong global.

[WL-997](https://ultimateskyrim.atlassian.net/browse/WL-997) Absorb Essence and possibly other spells don't have archetypes for spell research

**Solution:** Added appropriate archtypes for new requiem spells.

[WL-992](https://ultimateskyrim.atlassian.net/browse/WL-992) Left Casting/ Weapon swingind NOT working while standing

**Solution:** Installed Dual Wield Block, should be fixed

[WL-990](https://ultimateskyrim.atlassian.net/browse/WL-990) Sybille Stentor keeps walking outside and dying to sunlight

**Solution:** Increased Ms. Stentors base health so that the sun does not kill her outright.

[WL-989](https://ultimateskyrim.atlassian.net/browse/WL-989) I activated a training dummy and selected to train 2-handed skill for 4 hours. The skill gain was about 1/30 of a skill level. My 2 handed skill level is 27.

**Solution:** Installed Train and Study Requiem Patch

[WL-984](https://ultimateskyrim.atlassian.net/browse/WL-984) Starting a new game, when finish mapping the keys and show a modal saying its all ready and crash in the character creation menu fiss.dll\+4481

**Potential solution:** Added some `Utility.Wait()`'s to the FISS loading operations in the Wildlander startup script. There are still FISS operations in Hunterborn and MoreHUD that this would not account for, but this padding will hopefully be enough to prevent the issue.

[WL-982](https://ultimateskyrim.atlassian.net/browse/WL-982) Hunterborn not giving some materials

**Solution:** Issue here is that Venomous Spittle comes from Requiem, versus Hunterborn’s venom\(s\). I replaced the instances of Venomous Spittle within the blood vial recipe, and also replaced any other instances of Venomous Spittle with appropriate venom\(s\).

[WL-977](https://ultimateskyrim.atlassian.net/browse/WL-977) Remove non-smithing/metal recipes from Forge to assuage user confusion, add NoCraftingExperience keywords to all pertinent items

**Solution:** Any None-metal item no longer requires a forge to craft. but does not give smithing XP as a result

[WL-974](https://ultimateskyrim.atlassian.net/browse/WL-974) Erik the Slayer looks too old.

**Solution:** Model has been adjusted to suit his age.

[WL-973](https://ultimateskyrim.atlassian.net/browse/WL-973) No Light version of the Stormcloak Cuirass appears to exist in game.

**Solution:** Made the featured armor record back into Light.

[WL-972](https://ultimateskyrim.atlassian.net/browse/WL-972) Killed level 37 "Renald Bridgette" and when trying to loot his hooded robes of quickening they do not appear in my inventory

**Solution:** Hooded Robes were apparently using the wrong swap script

[WL-971](https://ultimateskyrim.atlassian.net/browse/WL-971) Thalmors believe Dragon Bridge is the Ultimate Rebel Village or something

**Solution:** Corrected the AI package of the Added Thalmor patrols so they dont think they are common bandits

[WL-968](https://ultimateskyrim.atlassian.net/browse/WL-968) Short male hairstyles clip with neck

**Solution:** Reinstalled HPH and ticked the option to patch the vanilla hairstyles. appears to have fixed the issues

[WL-966](https://ultimateskyrim.atlassian.net/browse/WL-966) The X hud button is cancelled out by too many actions

**Solution:** the improved / more airtight logic of the updated Hide HUD code fixes these issues.

[WL-961](https://ultimateskyrim.atlassian.net/browse/WL-961) Fort Hraggstad's outside trap door of the collapsed tower to the right.

**Solution:** No Snow Under Roofs was reverting Forts' re-instatement of the tower. Fort mod has been given precedence, fixing the issue.

[WL-954](https://ultimateskyrim.atlassian.net/browse/WL-954) In Honed Metal, if your select the option to have NPCs have rare materials, when you try any of the HM menu options, the menu closes, and the PC is frozen in place.

**Unable to Replicate.** This is likely fixed by the newest version of Honed Metal

[WL-953](https://ultimateskyrim.atlassian.net/browse/WL-953) CTD when trying to interact with Adrianne Avenicci Honed Metal dialogue additions.

**Unable to Replicate.** This is likely fixed by the newest version of Honed Metal

[WL-939](https://ultimateskyrim.atlassian.net/browse/WL-939) After loading my most recent saves I am able to play the game but after engaging in dialogue or about 3 minutes in, SkyrimSE.exe\+10B9F52

**Solution:** RLO Adds new models for the noble on horseback random encounter. One of these nobles is triggering the crash. Reverted to Vanilla.

[WL-937](https://ultimateskyrim.atlassian.net/browse/WL-937) Train Dummies are overpowered.

**Solution:** Removed the ability to gain experience from dummies by straight up hitting them; removed the Train and Study dummies from the list of dummies that grant xp. there is not a way by default to differentiate between skills. It would be possible in the future to un-globalize the experience multiplier per skill, but I don’t think it’s worth the effort right now.

[WL-936](https://ultimateskyrim.atlassian.net/browse/WL-936) Iron Lantern will not equip properly. Prompts character to place a storage chest upon equipping

**Solution** I'm going to add QuickLight ro replace Wearable Lanters. Perhaps in the future we can expand on quicklight to utilize an "oil" resource, the same as Wearable Lanterns.

[WL-933](https://ultimateskyrim.atlassian.net/browse/WL-933) Captain Veleth is being renamed by Real Names \(DLC2 guy fighting ash spawn\)

**Solution:** Added Captain Veleth to Real Names' exceptions formlist

[WL-929](https://ultimateskyrim.atlassian.net/browse/WL-929) Easy smithing Levels exploits

**Solution:** Added the NoCraftingExperience keyword to:

* All kindling
* All tinder
* Wooden Walking Stick
* Medicinal Salve

[WL-928](https://ultimateskyrim.atlassian.net/browse/WL-928) Dovah Sonaak textures being overwritten with Project clarity

**Solution:** Hid pertinent textures from Project Clarity.

[WL-926](https://ultimateskyrim.atlassian.net/browse/WL-926) I just hired Jenassa in Whiterun as a mercenary, was supposed to get charged 300 septims \(she is lvl10\), instead got charged 300 septims and then immediately another 215 septims for no apparent reason.

**Solution:** For some reason, hiring a mercenary sometimes “double charges” the player. I tried adding a check to the FLP hire/tame script to check for pre-existence in the Current Follower Faction, which hopefully will solve the problem.

[WL-924](https://ultimateskyrim.atlassian.net/browse/WL-924) Linen Monk Boots - Black \(swapped\) do not seem to be giving the swapped version

**Solution:** The swap script was using “SeparateHood” instead of “SeparateRobe” which maybe caused the issue????

[WL-921](https://ultimateskyrim.atlassian.net/browse/WL-921) When the Hall of the Vigilant is destroyed, the intact version of the Hall remains when it shouldn't

**Solution:** The issue is that NSUTR’s undestroyed version of the hall was not linked to the reference that enables when the Dawnguard questline starts \(when the hall is supposed to be destroyed\). I linked this version to that reference, and set its enable state to opposite of the parent \(so when the parent marker is enabled, this reference is disabled\).

[WL-920](https://ultimateskyrim.atlassian.net/browse/WL-920) Holding block does not cost any stamina

**Not an issue.** I vastly reduced the amount of stamina drain for blocking because NPC AI can’t account for it, and would turtle until their stamina was shot.

[WL-919](https://ultimateskyrim.atlassian.net/browse/WL-919) moreHUD carry weight does not update properly when bathing; reequipping a backpack, for example, will not update the total carry weight until player enters magic menu or receives an item

**Solution:** I added moreHUD’s refresh function `UI.Invoke("HUD Menu", "_root.AHZWidgetContainer.AHZWidget" + ".RefreshWidgets")` to the end of the animation events for bathing, both with and without soap.

[WL-914](https://ultimateskyrim.atlassian.net/browse/WL-914) Put EbonyMail armor crafting under Ebony crafting perk

**Solution**: Ebony Smithing requirement to Ebony Mail conversion recipes

[WL-913](https://ultimateskyrim.atlassian.net/browse/WL-913) Guards enter dialogue and interrupt when using forge or other objects

**Solution:** I removed the forcegreet package from Suspicious City Guards' stopquest scene. After testing, all of the other functionality remains intact except the annoying force greet

[WL-912](https://ultimateskyrim.atlassian.net/browse/WL-912) Guards comment negatively when training at the range...eg" don't do that", "Stop it" Please fix it for immersion

**Not an Issue:** Rather than removing the guard reactions when you swing your weapon, etc. \(which I do find cool\), I have prevented training dummies from providing experience when attacked directly, so there should not be a need to “fix” this

[WL-910](https://ultimateskyrim.atlassian.net/browse/WL-910) The gold a npc adds to their inventory after you train at them is not accessible for trade with the player

**Solution:** Issue resolved

[WL-909](https://ultimateskyrim.atlassian.net/browse/WL-909) Fort dawnguard dogs can be greeted or intimidated to hand over valuables.

**Solution:** Added conditions to Immersive Speechcraft quests preventing them from activating on the race DLC1ArmoredHuskyCompanionRace.

[WL-907](https://ultimateskyrim.atlassian.net/browse/WL-907) Sybille Stentor only pays close to nothing for any item regardless of value.

**Solution:** Issue resolved

[WL-898](https://ultimateskyrim.atlassian.net/browse/WL-898) Black Book Sallow Regent area is pitch black

**Solution:** ELE’s edits were causing weirdness with this cell, presumably bc of the unique darkness mechanic. Reverting the lighting templates/etc. fixed the issue and made the cell visible/navigable again.

[WL-896](https://ultimateskyrim.atlassian.net/browse/WL-896) using real names on Inconcequental NPC's Sometimes breaks the Interactions.

**Solution:** I gave all the Incon NPC’s their own names, which should prevent Real Names from running on them in the first place.

[WL-893](https://ultimateskyrim.atlassian.net/browse/WL-893) I purchased all the upgrades to Breezehome. Some containers aren't flagged as safe, mainly the wardrobes, end tables and cupboard on the main floor as well as upper floor. The chest in the master bedroom is also not flagged as safe container.

**Solution:** Many of the containers utilized by the housing mods are vanilla, and many of the vanilla containers are set to respawn by WACCF. I replaced \(hopefully\) all instances of these containers with custom empty/non-respawning versions, across all the player homes.

[WL-887](https://ultimateskyrim.atlassian.net/browse/WL-887) It looks like spending too much time \(15 \+ min\) in Racemenu at character creation starts an infinite load time.

**Unable to Replicate**. I left a character in initial race menu for ~30 minutes, loaded into the game just fine

[WL-886](https://ultimateskyrim.atlassian.net/browse/WL-886) Crafting any type of arrows or bolts gives insane amount of experience.

**Solution:** Added NoCraftingExperience keyword to the Quiver weapon records.

[WL-885](https://ultimateskyrim.atlassian.net/browse/WL-885) Hestla \(Vampire Smith in Castle Volikhar\) does not have Honed Metal options

**Solution:** Added Hestla to JobBlacksmithFaction.

[WL-881](https://ultimateskyrim.atlassian.net/browse/WL-881) You do not receive blessings of Azura, Mephala or Boethia in the Dunmer Temple in Windhelm

**Solution:** These effects were edited by Fozar’s so that you could only receive them if you had completed the corresponding Daedric quest. I added lessened versions of the blessings for players who have not yet completed the quests.

[WL-880](https://ultimateskyrim.atlassian.net/browse/WL-880) Missive to deliver weapon to prisoner in Cidhna Mine

**Solution:** Added all Cidhna Mine Expanded NPC’s to missives blocklist

[WL-878](https://ultimateskyrim.atlassian.net/browse/WL-878) I just came across "Return to Severin Manor" spell, and to be honest, that's just broken for Requiem

**Solution:** Disabled reference for the spellbook, added by Severin Manor Improvements.

[WL-876](https://ultimateskyrim.atlassian.net/browse/WL-876) Raven Rock blacksmith cannot craft or temper morrowind gear\(bonemold, chitin\)

**Solution:** Added the Bonemold and Chitin perks to Glover Mallory.

[WL-874](https://ultimateskyrim.atlassian.net/browse/WL-874) character spawns in the void

**Solution:** Interim fix is removing the Random option from the initial menu message. I think the reason this issue occurs is because our changes to Skyrim Unbound currently break some of its starts/presets, which is a larger issue with the current Skyrim Unbound implementation.

In the future, when we expand the starts, we should revisit the implementation. This will give us a chance to revisit the random feature as well.

A useful bit of code for implementing our own random feature will be `Utility.RandomInt()`, which allows us to cast an int’s value randomly \(e.g. `int option = Utility.RandomInt(0,10)`

[WL-873](https://ultimateskyrim.atlassian.net/browse/WL-873) CTD on saving, be it manual or quick, after getting the necromancers amulet and leaving the windhelm area. I can sometimes save once or twice after the amulet, usually thou CTD immediately. 0X0, 0x143CAC20360 and SkyrimSE.exe\+128C07

**Solution:** I Added [WIDeadBodyCleanup script](https://www.nexusmods.com/skyrimspecialedition/mods/62413/) to _unequip_ all items before the transfer, which apparently fixes the issue! 

[WL-870](https://ultimateskyrim.atlassian.net/browse/WL-870) After completing the Forsworn Conspiracy and going to Cidna mine peacefully I can not speak to anyone, draw any weapons, or interact with any objects.

**Not An Issue** / **Unable to Replicate**. When you go peacefully with the guards, there is a small moment before the guard lets you out where you are unable to interact with anything, but this appears by design. I am not sure if the update to Blood and Silver fixed this issue, or if it never existed to begin with, but I was able to interact with everyone in the mine past that point.

[WL-868](https://ultimateskyrim.atlassian.net/browse/WL-868) Honed metal broketh

**Unable to Replicate.** Very likely this was caused by the older version\(s\) and fixed with the update.

[WL-867](https://ultimateskyrim.atlassian.net/browse/WL-867) Followers are stuck in place after player waiting

**Unable to Replicate.** Perhaps fixed by the additional memory scripts can use to fire, or something borked over a long term playthrough for the user.

[WL-866](https://ultimateskyrim.atlassian.net/browse/WL-866) \[CTD\] I equipped a paper lantern than replaced it with an iron lantern and threw the paper lantern on the floor. SkyrimSE.exe\+AA07E4

**Unable to Replicate.** Could just be same ol Wearable Lanterns weirdness,

[WL-865](https://ultimateskyrim.atlassian.net/browse/WL-865) Riding Lydia - YIKES

**Solution:** Disabled the FLP dialogue options for… riding followers? whatever they are, they’re disabled now

[WL-863](https://ultimateskyrim.atlassian.net/browse/WL-863) When performing research \(eg 3 hours\) on visibility, an insane amount of experience is received on illusion and light.

**Solution:** Updated Plot’s spell research requiem patch, should fix this

[WL-862](https://ultimateskyrim.atlassian.net/browse/WL-862) vendor chest no lock in windhelm

**Solution:** Added a master lock to Ginda Ildram’s vendor chest.

[WL-860](https://ultimateskyrim.atlassian.net/browse/WL-860) There is no Abandoned Wolf Den, only a hole in the ground without any items.

**Not an Issue.** The abandoned wolf den is functioning as intended, i.e. it is just an abandoned wolf den with nothing in it. The user likely expected a dungeon, when the cell is intended as a place to rest.

[WL-859](https://ultimateskyrim.atlassian.net/browse/WL-859) Ancestor Glade extremely bright and saturated

**Solution:** The ancestor glade overarching worldspace was missing a lighting template record from ELE; forwarding this record to WildlanderFULL seems to have fixed the issue

[WL-858](https://ultimateskyrim.atlassian.net/browse/WL-858) Audio Overhaul Skyrim - Immersive Sounds Patch not carried over to Wildlander.esp

**Not an issue.** These edits are intended.

[WL-856](https://ultimateskyrim.atlassian.net/browse/WL-856) Alessandra be naked. \(priestess in Riften's hall of the dead\)

**Unable to Replicate.** Dunno what’s happening here

[WL-855](https://ultimateskyrim.atlassian.net/browse/WL-855) I can wear two sets of gloves, normal elven \(honed by Eorlund and enchanted\) and thalmor elven \(just enchanted, Eorlund cannot see them in the list and hone\). They are both in slot 33 \(checked in the inventory\).

**Solution:** The AMB thalmor variants did not have their proper Armor Addon/Armature records forwarded. Forwarding these records fixed the issue.

[WL-850](https://ultimateskyrim.atlassian.net/browse/WL-850) NPC bard "Karita" in the Windpeak Inn in Dawnstar has something wrong with her model/clothing. Her nipple can be seen with her default outfit.

**Solution:** Added an alternate version of the IB textures \(art, normal\) to Wildlander with no nipples/bits.

[WL-847](https://ultimateskyrim.atlassian.net/browse/WL-847) If you open the map and quickly pick a location to mark, there is a chance requiem fast travel restriction won't be enforced

**Solution:** Added Disable Fast Travel SKSE - No Janky Map UI

[WL-845](https://ultimateskyrim.atlassian.net/browse/WL-845) Riften boatman doesn't register you having the right amount of gold

**Solution:** The dialogue conditions were incorrect for ferrymen whose ferry costs were supposed to be FerryCostLocal; the dialogue was actually checking against FerryCost. Have updated all pertinent dialogues.

[WL-844](https://ultimateskyrim.atlassian.net/browse/WL-844) Adding and removing amulet from backpack leads to infinite experience

**Solution:** Removed the recipes for balance reasons. They are a neat idea, but a little odd in the wider scheme of WL, Like... why does wearing this random thing on my equipment give me a bonus

[WL-842](https://ultimateskyrim.atlassian.net/browse/WL-842) GIST and Requium Interaction - Soul Tomatoes do not act like Soul Gems

**Solution:** Added Xanza’s Requiem GIST patch mentioned in the description.

[WL-836](https://ultimateskyrim.atlassian.net/browse/WL-836) \[Gameplay\] You can use pep talk \("Greetings \(Speechcraft\)" option\) dialogue options on Dawnguard dogs

**Solution:** Added conditions to Immersive Speechcraft quests preventing them from activating on the race DLC1ArmoredHuskyCompanionRace.

[WL-835](https://ultimateskyrim.atlassian.net/browse/WL-835) Dead horse inventories cannot be looted without turning on manual loot option

**Solution:** Added a custom feature to Hunterborn whereby only horses will have the manual loot option. You can also loot them before Field Dressing, to ensure the items are not destroyed beforehand.

[WL-834](https://ultimateskyrim.atlassian.net/browse/WL-834) \[FLP?\] Beast Of Intangible, Ability to Change Race???

**Solution:** There were some leftover dialogue options applying to non-human actors. I removed an erroneous inventory dialogue option, and also routed the non-human “tactics” dialogue to the ordinary options \(while excluding things that didn’t make sense, like outfits and teaching spells\).

[WL-831](https://ultimateskyrim.atlassian.net/browse/WL-831) \[NPCS\] Some npcs have not had their facegen converted to High Poly Head. This mostly applies to npcs from the Bijin Mods. Some male npcs don't have high poly beards.

**Solution:** added proper headparts to Inconsequential NPC’s, Outlaw Refuges, Skyrim Sewers, JK’s, and Dawn of Skyrim.

[WL-828](https://ultimateskyrim.atlassian.net/browse/WL-828) Gold has too much weight if there is no system for converting gold weight/denominations

**Solution:** Have reduced gold coin weight to .001000 for the time being, from .002500.
