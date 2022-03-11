Source - Requiem Wiki - https://www.reddit.com/r/skyrimrequiem/wiki/skills/speech

<h1 id="wiki_.26lt.3B_speech_.26gt.3B"><strong>&lt; Speech &gt;</strong></h1>
<h2 id="wiki_merchant_branch"><strong>Merchant branch</strong></h2>
<hr />
<h3 id="wiki_haggling">Haggling</h3>
<blockquote>
<ul>
<li>Buy and sell prices are improved 1% per your Speech level.</li>
</ul>
</blockquote>
<h3 id="wiki_silver_tongue">Silver Tongue</h3>
<blockquote>
<ul>
<li>Player intimidation multiplied by 3.</li>
<li>Sell/buy prices improved by 10% when you&#39;re trading with opposide gender.</li>
</ul>
</blockquote>
<h3 id="wiki_merchant">Merchant</h3>
<blockquote>
<ul>
<li>Sell prices increased by 15%.</li>
<li>Player now can give 500 gold to merchant to increase his gold.</li>
<li>Every merchant will buy anything (not stolen) regardless of his profession.</li>
</ul>
</blockquote>
<h3 id="wiki_fence">Fence</h3>
<blockquote>
<ul>
<li>Stolen items can be sold to any merchant.</li>
</ul>
</blockquote>
<h3 id="wiki_leadership">Leadership</h3>
<blockquote>
<p>Your followers gain following bonuses:</p>
<ul>
<li>Damage with all weapons increased by 20%.</li>
<li>Conjuration, Alteration, Restoration, Destruction spells cost 15% less mana. NOTE: I see that Conjuration reduction is listed twice with the same effect, I assume this is a bug?</li>
<li>Amount of blocking damage increased by 75%.</li>
<li>Magicka and Stamina increased by 100.</li>
<li>Magicka and Stamina regeneration increased by 50%.</li>
<li>Carry Weight increased by 50.</li>
</ul>
</blockquote>
<h3 id="wiki_masquerade.2Fmasquerader.27s_guile">Masquerade/Masquerader&#39;s Guile</h3>
<blockquote>
<ul>
<li>Allows the Player to wear other faction armor to become undetected. Second rank of the perk improves the effect.</li>
<li>Exact mechanics are hidden in the scripts, but I found that following factions are referenced: Forsworn, Imperial, Necromancer, Stormcloak, Thalmor, Warlock.</li>
<li>Found that for Thalmor there are referenced only body and head items, so wearing chest piece and headgear could count as disguise (this is a speculation though).</li>
<li>When I look at disguise in CK it seems that only Thalmor are covered with the custom message player gets when being successfully disguised, along with chest + head reference. Other factions are only mentioned in a keyword REQ_DisguiseFactions.</li>
</ul>
</blockquote>
<p><a href="/u/Pinkishu" rel="nofollow">/u/Pinkishu</a> has some interesting thoughts after reading the source script of disguise:</p>
<p>Well from what I read:</p>
<p>When you equip an item, and you do have the disguise perk, and that item has the keyword for the faction, you can become disguised.
Factions possible to disguise as are Thalmor, Imperial, Stormcloak, Forsworn, Necromancer, and Warlocks.</p>
<p>Only High Elves can disguise as Thalmor, only Bretons as Forsworn.</p>
<p>Disguising adds you to the respective faction, so you are friendly with those NPCs. A message on the top left will also tell you that you are disguised: &quot;Now, they&#39;ll never recognize me!&quot; (or is it a messagebox? Not sure)</p>
<p>When you unequip an item with such a keyword it seems you go back to being undisguised.</p>
<p>While in disguise, you will lose disguise if hit by an aggressor which belongs to a faction friendly to you. It also seems some NPCs have a cloak spell that seems to &quot;hit&quot; the player (and thus breaking disguise I assume?), it has a 1000 units radius it appears. The NPCs that have that seem to largely be Warlocks, Hagravens, and Vampires. </p>
<p>While in disguise, <strong>but only if you don&#39;t have the second perk level</strong> it will check every 3 seconds if to blow the disguise. So all the following stuff only applies if you only have the perk on level 1. To know if your disguise is blown, it will get some 8 closeby actors it seems. Which have:</p>
<ul>
<li>detected the player</li>
<li>are not a teammate</li>
<li>are not part of the Player Faction (so not a the player basically I guess? No clue)</li>
<li>are on faction-friendly terms with the player (since you disguise as their faction, you are)</li>
<li>have Line-of-sight on the player</li>
</ul>
<p>It will go through all NPCs found that match those conditions (as said I think a maximum of 8). And calculate:</p>
<pre><code>(-1.67+905/Speech) * (LightLevel/300) * (1400/(DistanceFromNPC+1400))
</code></pre>
<p>If the player is sneaking the resulting value is tripled, if the player is instead sprinting the resulting value is doubled.</p>
<p>A random number between 0 and 100 is picked and if it is lower than the final resulting value, the disguise gets blown.</p>
<p>So effectively, higher speech means less chance to have your disguise blown.   </p>
<p>Wiki says the outdoors sunny day light level would typically be 90. Since it acts a a multiplier on the chance, the lower your light level, the less likely your disguise will be blown. I guess if they see you less well, they can&#39;t as easily identify you as someone not belonging there. But it isn&#39;t suspicious like sneaking is. 10/300 -&gt; 0.0333 so if before chance was 100 it is now 3.33. But 90/300 -&gt; 0.3 so if before the chance was 100 it would be 30.</p>
<p>Closeness matters obviously, the further away, the more the chance to be discovered drops.</p>
<p>If the player is sneaking the chance is tripled, I suppose because you act suspicious? If sprinting instead of sneaking it is doubled instead, probably because it catches attention.</p>
<hr />
<h2 id="wiki_dragonborn_branch"><strong>Dragonborn branch</strong></h2>
<hr />
<h3 id="wiki_lore_of_the_thu.27um">Lore of the Thu&#39;um</h3>
<blockquote>
<ul>
<li>Improves Shout recovery by 10%.</li>
</ul>
</blockquote>
<h3 id="wiki_descructive_urge">Destructive Urge</h3>
<blockquote>
<ul>
<li>As long as you meditate on the &quot;Yol&quot; word, all your shouts have magnitude increased by 15%. If you change the word you meditate on, effect won&#39;t be applied. The same goes for other perks concerning word meditation.</li>
</ul>
</blockquote>
<h3 id="wiki_indomitable_force">Indomitable Force</h3>
<blockquote>
<ul>
<li>As long as you meditate on &quot;Fus&quot;, you receive 50% damage from enemy shouts. Also, duration of enemy shouts is reduced by 50%.</li>
</ul>
</blockquote>
<h3 id="wiki_spiritual_equilibrium">Spiritual Equilibrium</h3>
<blockquote>
<ul>
<li>As long as you meditate on &quot;Feim&quot;, duration of your shouts is improved by 15%.</li>
</ul>
</blockquote>
<h3 id="wiki_the_way_of_the_voice">The Way of the Voice</h3>
<blockquote>
<ul>
<li>Gives you the power, which allows you once a day to shout without cooldown. The power lasts 5 seconds.</li>
<li>As the power is identical to the Nord racial, if you&#39;re a Nord it seems that this perk will double the duration of your racial. So it would mean 10 seconds of shouting without cooldown.</li>
</ul>
</blockquote>
<h3 id="wiki_tongue.27s_insight">Tongue&#39;s Insight</h3>
<blockquote>
<ul>
<li>By taking this perk, you exchange it for free Dragon Soul. You can repeat the process as long as you have perk points to spend.</li>
</ul>
<p>Side note: it&#39;s in a script so I couldn&#39;t confirm it in CK.</p>
<hr />
</blockquote>





<h2 id="wiki_other_useful_info_about_shouts">Other useful info about Shouts</h2>
<p>There&#39;s been a confusion about taking Indomitable Force perk. Some people though that it will make you immune to Unrelenting Force. Unfortunately that&#39;s not the case. However, it is possible to gain such immunity, and as it turns out - also immunity to Disarm Shouts. There are 3 ranks of each shout, depending on type of enemy. In my experience, strongest Unrelenting Force is found rather in the end-game, places like Skuldafn or Soul Cairn. <strong>Below are the stats requirements to make you immune to those shouts.</strong></p>
<h2 id="wiki_unrelenting_force">Unrelenting Force</h2>
<blockquote>
<ul>
<li>Rank 1 - knocks you down and deals 20 damage when you have 25 magic resist or less AND 250 health or less. It means that when you get either 26 magic resist OR 251 current health (not base), you will stop the effect.</li>
<li>Rank 2 - deals 40 damage, needs more than 35% magic resist or more than 400 health to be resisted.</li>
<li>Rank 3 - deals 60 damage, needs more than 50% magic resist or more than 600 health to be resisted.</li>
</ul>
</blockquote>
<h2 id="wiki_disarm_shout">Disarm Shout</h2>
<blockquote>
<ul>
<li>Rank 1 - needs more than 25% magic resist or more than 250 current stamina to be resisted.</li>
<li>Rank 2 - needs more than 35% magic resist or more than 400 current stamina to be resisted.</li>
<li>Rank 3 - needs more than 50% magic resist or more than 600 current stamina to be resisted (apparently this version is not used by Dragons; they seem to have separate disarm which cannot be resisted. It works though for Draugr/Wrathmans and the like).</li>
</ul>
</blockquote>