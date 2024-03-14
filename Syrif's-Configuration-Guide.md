> [!NOTE]  
> This is a community-created guide, not created by the developer himself.<br>Actual content to be formatted/revised .. info dump below.




***

***

# Attention

:warning: :warning: :warning: The screenshot links are broken and I don't have time yet to fix it. You can see them all here for now until I do: https://discord.com/channels/307520968895627264/1124456774737612981 :warning: :warning: :warning: 


# Syrif's Hekili Configuration Guide
## What is this guide?
> This guide is meant to help you make some basic configuration changes to Hekili to have it working better out-of-the-box for ***all*** specs.
### Does Syrif's opinion matter? 
> ***My wife says no :upside_down:*** .. but I have done a lot of coaching and customization with this addon and really pushed it to its limit in high end content.
> - Hekili user since 9.0
> - Straight 99s heroic raid Multiple classes/specs
> - CE (Sarkareth)
> - 3.5k io (DF Season 2)
> - multiple 99s and a 90-95 average mythic raid
> - Custom APL written for Fistweave (no it's not available anymore pls don't ask)
### Is the addon even any good?? My class discord flames anyone who mentions it.
> - [Spec tier list](<https://github.com/Hekili/hekili/wiki/Specialization-Tier-List>)
> - Hekili logs
>  - [BM Hunter CE Abberus](<https://www.warcraftlogs.com/character/id/72999928#difficulty=5&zone=33>)
>  - [BM Hunter Heroic Abberus](<https://www.warcraftlogs.com/character/id/72999928#difficulty=4&zone=33>)
>  - [Shadowpriest Season 2 high keys](<https://raider.io/characters/us/zuljin/Syrifpriest?season=season-df-2>)
>  - [Current tier prog](<https://www.warcraftlogs.com/character/id/77642992>)
>  - [Me learning a brand new class this tier with Hekili](<https://raider.io/characters/us/stormrage/Syrifmage>)
### Can I actually get good at a spec using this addon? Or will it be like having training wheels forever
>  I like to think I did (see above). A lot of people have a lot of opinions on this, personally I believe it's simply a tool and what it does for you depends on how you use it. To me, it's no different than a class weakaura pack which feeds you information about procs, buffs, uptime, etc. You can choose to learn from it or you can choose not to. You can choose to apply context by doing things like Cooldown Toggling (add link) and following the mentality in the Advanced Guide (still under construction).

───────────────────────────────
# Guide Table of Contents
### [Setting up the Visual display](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020132899143690>)
> - Weakauras
> - Weakaura UIs
> - Displays
### [Configuration and Settings](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020248150220851>)
> - Trinkets
> - Addon Performance
> - Subjective Settings
> - Keybinds
> - Macros
### [Class / Spec specific tips/tricks](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020626740695080>)
> - Fire Mage: Fire blast modification for smoother gameplay
### [Syrif's Guide To-do List](<https://discord.com/channels/307520968895627264/1190019880909537290/1190314181212254248>)
───────────────────────────────

# Setting up the visual display
[**click here return to the top**](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020012841390111>)
## Weakauras
### Wrath Classic UIs
> - [Feral Druid](<https://wago.io/fq2kK_NZz>) - **Stay**
> - [Assassination Rogue](<https://wago.io/ZQ7WTh_Uu>) - **Stay**
### Retail UIs
> - [Havoc DH](<https://wago.io/I3FTsNHXB>) - **Marthix**
> - [Devastation Evoker](<https://wago.io/IjYaVyaks>) - **AJ**
> - [BM Hunter](<https://wago.io/MoDcN8j2m>) - **Alarius**
> - [BM Hunter Edit/fork of Alarius](<https://wago.io/d_MN_Dj72>) - **Syrif**
> - [Frost Mage](<https://wago.io/1BDO2cVwK>) - **Syrif**
> - [Windwalker Monk](<https://wago.io/LbgUNqNLd>) -** Supz**
> - [Retribution Paladin](<https://wago.io/rkyJc5yZz>) - **Alarius**
> - [Shadow Priest m+ UI](<https://wago.io/wT7KqvI-L>) - **Syrif**
> - [Enhance Shaman](<https://wago.io/SJAPy5qBG>) - **Alarius**
> - [Warrior (all specs)](<https://wago.io/yVF0ro7zs>) - **Empoleon**
> - [Warrior (all specs)](<https://wago.io/gk2SmQSZm>) - **AJ**
> - [Celestial UI (ElvUI) multi-class](<https://wago.io/o7b6LMqqD>) - **Meep**
### Other Weakauras
> - [Status / Toggles](<https://wago.io/HekiliToggles>) - **Hekili**
> - [Status / Toggles edit](<https://wago.io/uq77x1UL2>) - **Falaenx**
> - [Hekili Trigger](<https://wago.io/JksSkiOp7>) - **Crelam**
───────────────────────────────
## Displays
**__*NOTE:*__** my profile export can be found [here](<https://discord.com/channels/307520968895627264/1190019880909537290/1200316402599460934>) and it should be imported [here](<https://cdn.discordapp.com/attachments/1124456774737612981/1200316771979231282/image.png>). Doing this allows you to skip most of these steps.
### From the `Displays` -> `Primary` -> `Icons` tab, [do the following](<https://cdn.discordapp.com/attachments/1124456774737612981/1200313486253760592/image.png?ex=65c5ba0b&is=65b3450b&hm=f59cb9e38f4af85945d34da04b5f5f890e0ec0e8808983ea518b5fece1651f31&>)
> - Make your display either 3 or 4 `Icons Shown`. Personally I do 3, adding more buttons takes more resources and they often end up changing due to procs anwyays
> - Make button #1 larger than the next 2-3 by making the size of `Primary Icon` larger than `Queued Icon` right below it on the same tab
### Move to the `Keybinds` tab and [do the following](<https://cdn.discordapp.com/attachments/1124456774737612981/1200314406203039774/image.png?ex=65c5bae7&is=65b345e7&hm=95b775b3a22e9927280dd1be99e43df8877379f057e5186b0175910ca09bd3a0&>)
> - Make sure the keybinds are larger and outlined, especially if your keybinds are not 100% memorized.
> - I also recommend centering it
### Place the rotation [beneath your characters feet with enough room to see swirlies below you](<https://cdn.discordapp.com/attachments/1124456774737612981/1200334418179539016/image.png>). If you want to do it vertically, do it beside your character but I've personally always done horizontal.
> - You can do this by dragging the icon display while Hekili's options are open. You can drag the UI window out of the way if needed.
### Actionbar flash mode (Spellflash) 
> - If you are interested in using spellflash instead of the Hekili queue, [go here and configure it](<https://cdn.discordapp.com/attachments/1124456774737612981/1200316141814423612/image.png>)
>  - Try it if you wish. I've heard it works great for heavy-proc specs.
>  - Has an issue with macros, see #faq for more details
### From the `Toggles` in the upper-left, tab go to  `Interrupts and Defensives` and choose [one of the following for your interrupts](<https://cdn.discordapp.com/attachments/1124456774737612981/1200318414615486484/image.png>):
> - Disable it or enable it, or
> - Enable the `Filter M+ Interrupts (DF Season 3)`
> - Showing separately is up to you
> - [Fire Mages try this](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020626740695080>)


───────────────────────────────
───────────────────────────────
───────────────────────────────
# Configuration & Settings
[**click here to return to the top**](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020012841390111>)
### Trinkets
> - [Turn off most trinkets](<https://cdn.discordapp.com/attachments/1124456774737612981/1200319240520089640/image.png?ex=65c5bf67&is=65b34a67&hm=1f28070709a424fff486b6c6de48afb9d44ff86b3247a03a988f754894e0124c&>) (under the `Gear and Items` tab), unless you need to do something really specific with a trinket such as puzzlebox
>  - Most trinkets will be macro'd to your CDs anwyays, so this just makes noise in the rotation bar by leaving it on. 
>  - Unfortunately you need to do it per-trinket-per-spec, or turn off items completely in the action list.
### Addon Performance
> - ***IMPORTANT***: Under `[SPEC]` -> `Performance`, you should [***lower the setting***](<https://cdn.discordapp.com/attachments/1124456774737612981/1200324620709023795/image.png?ex=65c5c46a&is=65b34f6a&hm=e23717b1fdd589686a82619d42bbe706ef9d85e55cfe6a2e4e28d4f170ceada5&>) for `In-Combat Period` in order to get the fastest recommendations
>  - This will make Hekili seem much faster/smoother
>  - Slow pcs may struggle with this setting. If you do, reduce the 3 icons displayed, or make this time period a bit longer. Start with 0.05 or 0.1 and keep an eye on your FPS and input lag, the addon lag, etc. Adjust as needed until it feels good.
>  - You will need to do this for each spec for now
> - Set your spell queue window to ping + 150 as a baseline, adjust as necessary until it feels natural and you're able to change your globals "at the last second"
>  - You can use [this weakaura](<https://wago.io/8g88Gj3sn>) or alternatively [this guide](<http://thedefiantguild.com/forums/discussion/15431.html>) to set the window
>  - with a fast reaction time, this can allow you to apply last-second Hekili recommendations, and will make proc-heavy specs feel better.
>  - with too small of a window, you may miss out on GCDs over the course of a fight
>  - with too big of a window, you may cast the wrong GCD
> - Increasing your FPS and reducing your CPU use
>  - [Watch this video by Quazii on WoW settings](<https://www.youtube.com/watch?v=-vR6nJLLoe4>)
>  - Try Directx11 instead of Directx12. Results vary by card.
### Subjective settings
> - `SPEC`  -> `Core` tab
>  - Read your spec options and see what makes sense for you. Try out different ones.
>  - For dot/ranged classes, you may need to play with **SPEC -> Targeting** to get it feeling right. Personally I turned target swaps off on my shadowpriest, but left them on with my feral. You'll figure out what feels right for you.
> - [Recommended Ranged Spec Settings](<https://cdn.discordapp.com/attachments/1124456774737612981/1200326302650073188/image.png?ex=65c5c5fb&is=65b350fb&hm=1c5a81dd6704eddb849899c7d51f90c3643562f116cf3d835501e1de6f4d9391&>)
> - [Recommended Melee Spec Settings](<https://cdn.discordapp.com/attachments/1124456774737612981/1200327796518563930/image.png?ex=65c5c75f&is=65b3525f&hm=8da986e1e67ec0e6aa9d612e4bb2527bf450d06c7dbe076358ee9b4e33f63aff&>)

### Abilities tab
> - If you are a multi-bar user (such as a shapeshifting druid or a rogue in stealth), you may need to [hard-code the keybind](<https://cdn.discordapp.com/attachments/1124456774737612981/1200328913226842154/image.png?ex=65c5c869&is=65b35369&hm=acff87c1b21b3cb1e15c293f5d2b80a7d7bdb3f11603fd4028bf9d06d0909dd4&>) for some abilities so Hekili doesn't get confused when you swap forms. Check the #faq for more info on keybinding issues
> - If you have any macros that don't show the correct tooltip, you will need to do this as well.
### Cooldown Toggling - AKA, the Hekili Cheatcode
> - **VERY IMPORTANT**: Under the `toggles`, you should keybind `Cooldowns` to something you can use easily.
>  - I left mine as the default alt-shift-r, personally. There is also a [clickable weakaura](<https://wago.io/HekiliToggles>) for it
>  - If you're at the end of a pack, a boss is about to phase, or you need to hold cooldowns, TOGGLE THEM so you don't send them like an idiot. Then turn it back on when it's time. 
>  - At some point, you'll probably forget to re-enable them and also feel dumb. You'll get used to it. 
>  - This is the first step towards applying context and beginning to use Hekili as a tool rather than a Dance Dance Revolution Simulator 
>  - You also want to NOT use cooldowns separately (aka, show them IN the rotation), this matters a lot for specs who have specific openers, rotations or resource pooling before popping CDs.
>  - Learning this technique is what makes Hekili more powerful than what people on Reddit and Class Discords claim the addon is
### Display mode
> - Use `automatic` mode under `Toggles` --> `Display Control` (it dynamically changes your rotation to AoE as it detects multiple targets in accordance with your targeting settings), especially as melee. 
> - For ranged casters, you may prefer dual bars, try out both

- **__*Practice.*__** Don't be scared to diverge from Hekili and overwrite its decisions based on context clues around you such as being forced to move, boss phases, mechanics, priority damage, etc.
───────────────────────────────
## Keybinding

### Under Construction

## Macros

-  Toggle "funnel" mode on/off for specs such as Sub Rogue
 -  `/hek set priority_rotation`


───────────────────────────────
# Class Specific Tips & Tricks

## Fire Mage: Fire Blast Trick

> Another trick that can help with managing Fire Blast is to put Fire Blast on one of the main toggles (/hek > `Abilities` > `Fire Blast` > Require Toggle: `Cooldowns`, `Interrupts`, or `Defensives`).  Assuming you selected `Interrupts`, you can set the Interrupts to Show Separately (/hek > `Toggles`), then Fire Blast will pop-up in that display instead of refreshing inside the Primary display.  This adds some stability to recommendations.


# [click here to return to the top](<https://discord.com/channels/307520968895627264/1190019880909537290/1190020012841390111>)

## Import my display settings
```
Hekili:TA1wZnQnu4FrXdGnG5Xex7gpnb7gyNE5bTvgKnAIarfc749H(BVNJe2yyDNDNP7Kmd665Y3335itCjPKKCQMrI9C8M546fmXXD28PbKe95AgjPrFwaFQPNfsAoE8TkEjvDghYkRLNyQswL2mTIUtWYjprsoiKNWVub)qfj5LLRG93lR0jw7L(86f)YMpL(Y64LKKZKyhsYhK4hC9ijzsHub2l218VhS5K5UrboHrK4P4rJNH7ObZxLvaNn5PnPPBETZd8VaPJBij5VBzT2WbxNK8OItf)ZFftvki60Dr5Wa34CE1bawy7PTc9W4XzsKFxiHdWOzYuV(aQuMJOf)dM4w)xWpuairHgMaNIxLZZOAPQzK3)WaexYQ3w)ZpNERzm4eC)DTCHEDfUKuLZuOZt0u1bMEGf3DXI94IxWf4Ei215RBOORSZxZhUMm3TpT)pWxfT6aBukALv0DCbxF2CxbTPyuuNjl3r12rxD(Q5H(rrZMo1pWZnAAKhz)d(t7dOvbZIIM66577f54f4hG7h0hKnT11kwtdA2DcE174G9avLBGgystnd8pqPGkCNc5Rk88XUooDN8P(vXZBLAbEMKfP8flJtx(gkEe0ZgUyi0)DILJPG9uqwDraCx0UJOzIJT8fsPixEQYeJw8(ZFo(XEkpDZwBfj7dnRk3kkhCv0z7SARHmZEEpTyktYa6RzurITczCXQUGN9Ufq9X5VZy1pcqEM(nQMlrxw1wUotcboCviJwb83mGUJMpl0jC2CxKsNnhXHvpe4f5hgg6fonk0jyEiUL)aP2xKYslGPOLSxyhbgc4sGD4n1a)SvYrGeqdi(P1qmunUGCi711n7cjFpMcyiFNXfYxAp9DW(FZEwGmdqRJSujjjzXBlxg3LFjAfvtjjVU8Nw)Px7SKP)oxbymKCx7OCINRlaFcYC5(9nm9VtIdVJcWKVMU7xZ5MAAgY7afMuWmT0UXo)X96F19eIDMH3pVd7awD4)DbYWNrU43RXkRMcyc7xrKWEdq6kWNSYOnMjw4(LVEPfF744m(E1LZV6E1KzBLk9MJmLIBRF)aVQD5)0koNeCRf6E7YBGg8MThj2glwwwc3P0IraNtB0BzkUeAP5c0vfis6F(oP2o45osevTfqyUPSIVybAZUd8BwXcU)rEdVRXnqC08JaIB9F9rJuRRVnMKOTEv2wPT9nOItydrt6BouQ55kZcurDb1msFDXlVLI6hqPimWxElvGFvmAgwdy0Os7NwTSekmYSnZQpw)JoEU(Zn6AB0vuRn)r(3)
```