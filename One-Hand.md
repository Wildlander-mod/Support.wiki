# --Mechanics--

## [ Attack Stamina Cost ]

In Requiem, attacks with weapons cost a bit of stamina. The cost differs wih 1H / 2H, and scales with weight of the weapon. Meaning, a dagger will cost less stamina per swing than a mace.

Depending on your One-handed skill level, the Stamina cost for attacks with One-handed weapons will decrease more : at 100 One-handed skill, it will cost 1/4 of what it takes at 0 One-handed skill.

## [ Perk Bonus Calculation ]

Attack Speed bonuses are additive for each perks. If you have Flurry (Rank 2) and Sword Focus (Rank 3), the bonus is : 25% (Flurry) + 24% (Sword Focus) = 49% faster attack speed.

Power Attack damage bonuses are multiplicative for each perks. If you have Powerful Strikes and Storm of Steel, Power Attacks do : 1.2 (Powerful Strikes) * 1.25 (Storm of Steel) = 1.5 --> 50% more Power Attack damage.

Power Attack cost reduction bonuses are multiplicative for each perks. If you have Penetrating Strikes and Dexterity (in Evasion skill, when wearing no heavy armor), Power Attacks cost : 0.5 * 0.76 = 0.38 --> 62% less Power Attack Stamina cost (38% of original cost).

## [ Armor Penetration when Dual-Wielding ]

When Dual-Wielding different types of One-handed weapons, One-handed Armor Penetration given from Focus perks are halved for each weapon. So if you have unperked weapon in one hand, you'll have even less Armor Penetration than when single-handed.

When Dual-Wielding, Armor Penetration is shared for both hands. So if you have perked Sword and Dagger in your hand, they will have same Armor Penetration.

If you have 14 Armor Penetration for your sword and 30 Armor Penetration for your mace, you will get (14+30)/2 = 22 Armor Penetration.

## [ Abbreviations ]

* 1H : One-handed (the skill or the weapon type)
* DW : Dual-Wield
* AP : Armor Penetration
* AR : Armor Rating

# --Damage Types--

Damage Types implemented by Requiem. Weapons are assigned one damage type, and Creatures are Sometimes given extra Damage Type Resistances that function as extra Armor Rating against each damage types.

|Type |	Default Source |
|--|--|
|Slashing |Sword, War Axe
|Blunt 	|Mace
|Pierce |Dagger

|Rank |Bonus Armor|
|--|--|
|1 |60
|2 |120
|3 |180
|4 |240
|5 |300

# --Perk Analysis--
![image](https://user-images.githubusercontent.com/26418143/157493178-ba6ed0b4-30ef-4db2-9699-3fb03a8f66a8.png)


**Weapon Mastery I** Diligent practice bolsters the damage and ease of your one-handed and unarmed attacks.<br>[Damage x 1.2, -50% weapon weight penalties]<br>
**Weapon Mastery II** Improved fighting techniques bolster the damage and ease of your one-handed and unarmed attacks.<br>[Damage x 1.4, -50% weapon weight penalties]
<br>
<br>
**Martial Arts** Unarmed power attacks deal 30 more damage and cost 66% less stamina.
<br>
<br>
**Penetrating Strikes**- One-handed power attacks are easier to execute, and further penetrate enemy armor.<br>[-50% power attack stamina cost, +5 armor penetration]
<br><br>
**Dagger Focus I** - Your basic dagger skill increases sneak attack damage and expertise.<br>[Irresistable sneak attack damage x 1.25, +10 armor penetration]<br>
**Dagger Focus II**- Your advanced dagger skill increases sneak attack damage and expertise.<br>[Irresistable sneak attack damage x 1.55, +20 armor penetration]<br>
**Dagger  Focus III** - You have mastered the deadly art of the dagger.<br>[Irresistable sneak attack damage x 2, +30 armor penetration]
<br><br>
**War Axe Focus I** - Your basic war axe skill increases damage and armor penetration with one-handed chopping weapons.<br>[Damage x 1.05, +10 Armor Penetration]<br>
**War Axe Focus II** - Your advanced war axe skill further increases damage and armor penetration with one-handed chopping weapons.<br>[Damage x 1.15, +20 armor penetration]<br>
**War Axe Focus III**- Your masterful skill with one-handed War Axes further enhances his attacks.<br>[+24% attack speed, +21 armor penetration]
<br><br>
**Mace Focus I** - Your basic skill with one-handed maces enhances armor penetration.<br>[Power attack damage x 1.05, +15 armor penetration]<br>
**Mace  Focus II**- Your advanced skill with one-handed maces further enhances armor penetration.<br>[Power attack damage x 1.1, +30 armor penetration]<br>
**Mace  Focus III**- Your masterful with one-handed maces renders enemy armor almost useless.<br>[Power attack damage x 1.15, +45 armor penetration]
<br><br>
**Sword Focus I** - Your basic skill with one-handed blades enhances your attacks.<br>[+8% attack speed, +7 armor penetration]<br>
**Sword Focus II** - Your improving skill with one-handed blades further enhances your attacks.<br>[+16% attack speed, +14 armor penetration]<br>
**Sword Focus III** - Your masterful skill with one-handed blades further enhances your attacks.<br>[+24% attack speed, +21 armor penetration]
<br><br>
**Powerful Strike** - Your one-handed and unarmed power attacks shatter bone and sinew.<br>[Power attack damage x 1.2]
<br><br>
**Powerful Charge** - Your sprinting power attack propels you through the air and deals terrifying damage. <br>[Unlocks sprinting power attack, -25% weapon weight penalties]
<br><br>
**Stunning Charge** - Your expertly utilize your weight and momentum during forward power attacks.<br>[Forward power attacks can knock down]
<br><br>
**Flurry I**- One-handed and unarmed attacks are 10% faster.<br>
**Flurry II** - One-handed and unarmed attacks are 25% faster.
<br><br>
**Storm of Steel** - Power attacks deal 25% more damage when dual-wielding one-handed weapons.


