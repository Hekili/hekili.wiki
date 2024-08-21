### FAQ Summary / Overview
These are the most commonly asked questions and issues experienced by users
| **Category** | **Question / Issue** |
| :---: | --- |
| [Rotation / Performance](https://github.com/Hekili/hekili/wiki/Frequently-Asked-Questions#rotation--performance) | - I don't recognize this icon, what is it?<br>- I feel like X Spec damage is low, anyone else?<br>- My cooldowns or trinkets don't show up!<br>- The rotation is wrong!<br>- The addon doesn't tell me how to heal people!<br>- The addon isn't working very well while levelling<br>- How do I reset my spec / APL / Profile<br>- Does X dps spec work good?<br>- Fire mage bad?? |
| [UI / Display](https://github.com/Hekili/hekili/wiki/Frequently-Asked-Questions#ui--display) | - My keybinds are wrong!<br> - How do I change the icon for a spell<br>- What's up with SpellFlash?<br>- Can I modify the flash texture? |
| [Configuration / Customization](https://github.com/Hekili/hekili/wiki/Frequently-Asked-Questions#configuration--customization) | - What are the recommended settings for X? How do I make it more efficient or faster? |
| [Custom Rotation/Priority](https://github.com/Hekili/hekili/wiki/Frequently-Asked-Questions#custom-rotationpriority) | - How do I import a profile from SIMC / Raidbots / Some YouTuber<br>- How do I make it so X ability does Y?<br>- How do I make a specific opener? |
| [Development / Technical](https://github.com/Hekili/hekili/wiki/Frequently-Asked-Questions#development--technical) | - Vanilla classic / SoM / SoD?<br>- Wrath classic?<br>- PTR when?<br>- I downgraded to fix an issue, what now?<br>- Addon CPU Usage says Hekili is using 60% of my CPU!<br>-Automation / Clickable weakaura?|

# FAQ & Common Issues
> [!TIP]
> Click a question / issue to reveal the answer!<br>Don't see your question here? Ask in our Discord!
## Rotation / Performance
<details> 
  <summary> <b>I don't recognize this icon, what is it?</b> </summary>
<ul>
<br><li>95% of the time it is a trinket or the mage water elemental pet spell <a href="https://www.wowhead.com/spell=33395/freeze">Freeze</a></li>
<li>You can pause Hekili with <code>alt-shift-p</code> and mouseover the recommendation to see the name of it. Don&#39;t forget to unpause (using the same keybind).</li>
</ul>
</details>
<details> 
  <summary> <b>I feel like X Spec damage is low, anyone else?</b> </summary>
<br><p><strong><em>Before</em></strong> posting in Discord or a Github issue, ask yourself these questions:</p>
<ul>
<li>Did you read this FAQ and the <a href="https://github.com/Hekili/hekili/wiki/Syrif&#39;s-Configuration-Guide">Configuration Guide</a>?</li>
<li>Are your cooldowns enabled? </li>
<li>Are you running a custom priority?</li>
<li>Do you actually have gear?</li>
<li>Do you have logs, details meters, snapshots?</li>
</ul>

If you answered yes to all of these, ask in our discord!
</details>
<details> 
  <summary>My cooldowns or trinkets don't show up! </summary>
   <br><p>You probably have your cooldowns disabled, as this is the default setting. </p>
<ul>
<li>Try enabling them with one of the following methods<ul>
<li>The toggle hotkey (<code>alt-shift-r</code> by default)</li>
<li>Right click the minimap icon for Hekili and select the cooldowns from there</li>
</ul>
</li>
</ul> 
</details>
<details> 
  <summary>The rotation is wrong!</summary>
   <br><p>If you think there is an issue with the rotation, you should do the following</p>
<ul>
<li>Visit <a href="https://github.com/Hekili/hekili/wiki/Reporting-Issues">Report an issue</a></li>
<li>Submit a ticket with references to Sims, class guides, logs, snapshots, etc, and explain what exactly the issue is</li>
<li>Instead of trying to fix it for yourself via custom priority, submitting a ticket will get it fixed for everyone as well as ensure peer review. There are a lot of skilled and knowledgeable players in the discord of many specs/classes.</li>
</ul>
</details>
<details> 
  <summary>The addon doesn't tell me how to heal people! </summary>
   <br> This addon is to help you do max damage as a healer during downtime or world content. Not to help you heal.
</details>
<details> 
  <summary>The addon isn't working very well while levelling </summary>
   <br> The addon is not intended for lower levels. It may or may not work with a great deal of variance between specs/classes.
</details>
<details> 
  <summary>How do I reset my spec / APL / Profile </summary>
   <br> <p><img src="https://github.com/Hekili/hekili/assets/139663837/fc7d1359-712d-47a7-a168-b04dab5d92b4" alt="image" width="700"></p>
</details>
<details> 
  <summary>Does X dps spec work good? </summary>
   <br> <p>Yes<sup>Except maybe Fire Mage</sup>. See the <a href="https://github.com/Hekili/hekili/wiki/Specialization-Tier-List">Spec tier list</a> for more thoughts, but don't put too much weight into it. Play what you want to play.</p>
</details>
<details> 
  <summary>Fire mage bad?? </summary>
   <br> <p>Fire Mage presents a unique problem for the addon to solve.  Fire Mages can cast Fire Blast while casting other spells, and need to react quickly to critical strike streaks (for <a href="https://www.wowhead.com/spell=48107/heating-up">Heating Up</a> and <a href="https://www.wowhead.com/spell=195283/hot-streak">Hot Streak</a>).  Regarding casting while casting, this means that some of the shortcuts the addon takes for other classes are not available, because we have to potentially time a Fire Blast based on when a critical strike is anticipated to happen during your current cast.</p>
<p>This addon will predict guaranteed critical strikes, but most are not guaranteed, so all the addon (and you, yourself) can do is react once the critical strikes occur.  This can cause recommendations to change suddenly when your Fireball or Pyroblast or other projectile spells impact your target and crit.</p>
<p>Because of this volatility, showing a large number (4+) of recommendations is counterproductive as your Hot Streak is likely to have changed within 2 or 3 GCDs under most circumstances.  You may find the addon more efficient by downgrading your Primary display to show 1 or 2 suggestions.</p>
<p>Another trick that can help with managing Fire Blast is to put Fire Blast on one of the main toggles (/hek &gt; <code>Abilities</code> &gt; <code>Fire Blast</code> &gt; Require Toggle: <code>Cooldowns</code>, <code>Interrupts</code>, or <code>Defensives</code>).  Assuming you selected <code>Interrupts</code>, you can set the Interrupts to Show Separately (/hek &gt; <code>Toggles</code>), then Fire Blast will pop-up in that display instead of refreshing inside the Primary display.  This adds some stability to recommendations.</p>
</details>

***

## UI / Display

### Spellflash
<details> 
  <summary>What's up with Spellflash? </summary>
   <br> <p><a href="https://www.curseforge.com/wow/addons/spellflash">SpellFlash</a> is a separate addon that has another <a href="https://www.curseforge.com/members/bigredbrent/projects">owner and maintainer</a>.  It is included in this addon because of the popularity of its functionality, but I am at the mercy of that project&#39;s owners with regard to how well its functionality works.  When Blizzard makes a breaking update, such as breaking macro detection, then SpellFlash may stop flashing on macros.  When that happens, then we must wait for SpellFlash to update and resolve the problem.</p>
</details>

<details> 
  <summary>My Spellflash isn't working </summary>
   <br> If you have SpellFlash (or SpellFlashCore) installed as a separate addon, remove it. You may also need to confirm your keybinds if it isn't working for macro'd spells.
</details>

<details> 
  <summary>Can I modify the Spellflash Texture? </summary>
   <br> SpellFlash sets up a single texture per action button, so this addon can allow you to pick the flash texture for all displays, but all displays will share that same texture.  If you need to distinguish display flashes from one another, you can use texture size or color to make that distinction.
</details>

### Other UI Topics
<details> 
  <summary>My keybinds aren't showing up correctly </summary>
   <br> Keybind detection relies on action bars being configured similar to Blizzard defaults.  That means if you have used action bar pages in a strange order, have abilities duplicated on hidden bars, or even use a bar addon that is not supported, the addon may not detect the correct keybinding. There is currently a Blizzard issue with macro detection that often impacts keybinding detection.

### How to fix
* Reset your actionbars
* You can go to `/hek` > `Abilities` and set Override Keybind Text to the correct keybind to be displayed.

![image](https://github.com/Hekili/hekili/assets/139663837/eb28dad1-84f3-4f3c-bd3a-d046f95f0edd)


</details>

<details> 
  <summary>How do I change the icon for a spell</summary>
   <br> <p>In the addon, Navigate to the <code>Abilities</code> page, select the ability from the dropdown, and mouseover the <code>Icon Replacement</code> box for instructions.</p>

</details>

***

## Configuration / Customization

<details> 
  <summary>What are the recommended settings for X? How do I make it more efficient or faster? </summary>
   <br> <p><a href="https://github.com/Hekili/hekili/wiki/Syrif&#39;s-Configuration-Guide">Check out this community-made settings/config guide for recommendations</a></p>

</details>

***
## Custom Rotation/Priority

<details> 
  <summary>How do I make it so X ability does Y? </summary>
   <br> Refer to <p><a href="https://github.com/Hekili/hekili/wiki/Custom-Priorities">this page about customizing the APL</a></p>
</details>

<details> 
  <summary>How do I make a specific opener? </summary>
   <br> You don't want to, as it could cause a lot of issues. What if a certain ability is missed? What if someone pulls the boss early? The addon is based on action priority lists, just like the sims. However, if you are determined to do so you can refer to <p><a href="https://github.com/Hekili/hekili/wiki/Custom-Priorities">this page about customizing the APL</a></p>
</details>

***
## Development / Technical


<details> 
  <summary>Will you support Vanilla Classic, SoM, SoD?</summary>
   <br> Just use a weakaura pack or TellMeWhen, support for these game versions is not planned with this addon.
</details>

<details> 
  <summary>Wrath Classic? </summary>
   <br> Yes, this addon works with WoTLK! Support isn't as thorough, but there are community members helping to keep things up to date. Check out the #wrath-classic channel in our Discord.
</details>

<details> 
  <summary>PTR When? </summary>
   <br> This addon lives downstream of both the World of Warcraft game client and SimulationCraft, which is used by class/specialization theorycrafters to verify the optimal action priorities used for each specialization.  Essentially, the addon must be configured to emulate the actual game and have action priority lists available for each specialization before it is truly useful on a PTR realm.  Since there are frequently multiple waves of changes on the PTR realms, both SimulationCraft and Hekili tend to wait a bit to make major changes.  This keeps both projects from completing a lot of throwaway development and testing work that is often replaced at the last minute.<br><br>

Once the PTR and SimulationCraft have stabilized a bit, the addon tends to update within a day or two.  This is true for the live game as well as the PTR.  It's typical that the addon will need to update frequently after a major patch as hotfixes and simulation updates also occur at the same time.
</details>

<details> 
  <summary>I downgraded to fix an issue, what now? </summary>
   <br> If people downgrade, they should no longer need to reset priority packs.  It will revert whenever the stored pack's version doesn't match the existing pack.
</details>

<details> 
  <summary>Addon CPU Usage says Hekili is using 60% of my CPU! </summary>
   <br> Hekili may use 60% of the total CPU time your addons are using, but it isn't using 60% of your CPU.  The addon does require higher CPU usage compared to other, more passive addons.  You can reduce the number of icons displayed to reduce the addon's workload, or increase the in-combat update period, but beyond that if the addon impacts your performance adversely you should not use it.
</details>

<details> 
  <summary>Automation / Clickable weakaura? </summary>
   <br> The developer of this addon has not, does not and will not support any form of automation/botting in World of Warcraft. Discussion of the sort is strictly prohibited in our community.
</details>

***