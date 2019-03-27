After following the [linked instructions](https://github.com/Hekili/hekili/wiki#installing) to install Hekili, start (or restart) your WoW client.  Upon starting WoW and entering the game on a supported specialization, you will be able to see a panel of four icons -- this is the addon's default layout.

![Default Hekili Layout](https://camo.githubusercontent.com/2e0aa4c2558ee1b59a20085a5a0f2ee790cdac98/68747470733a2f2f692e696d6775722e636f6d2f644d59545446762e706e67)

In the display above, the addon is recommending your next four abilities in combat.  In the case of this Enhancement Shaman, that is Lightning Shield, Rockbiter, Flametongue, and Sundering.

## Toggles
The addon has a system that allows you to enable or disable certain types of recommendations in combat.  For example, the **Cooldowns** toggle lets you turn off recommendations for your big damage cooldowns until you toggle them back on.  This is useful because sometimes you are saving cooldowns for a specific phase of a boss fight, or you may simply wish to manage cooldown usage on your own.

The default toggle for **Cooldowns** is `ALT+SHIFT+R`.  When you press the toggle, you will see text stating `Cooldowns: ON` or `Cooldowns: OFF`.

Toggles can be changed via `/hekili` in the **Toggles** section.

![Toggles section of Hekili configuration interface.](https://i.imgur.com/RpVPPbd.png)

The key toggles to be aware of when first using the addon are **Cooldowns**, **Defensives** (for tanks), **Interrupts**, **Potions**, and **Display Mode**.

### Cooldowns
Cooldowns refer to your damage cooldowns that you will use during key phases of fights.  In general, if a damage ability has a cooldown larger than 60 seconds (and no cooldown reduction effects impacting that ability), it will be treated as a cooldown and will be subject to this toggle.  You can also manually adjust whether an ability is a cooldown via `/hekili` > **Abilities** (or **Gear and Trinkets**).

When Cooldowns are toggled **OFF**, any ability linked to this toggle will not be available for recommendation.  Additionally, the addon will act as though the ability is on cooldown for its full cooldown duration.

### Defensives
Tanking specializations have active mitigation abilities that are important to use for survival purposes.  If Defensives are toggled **ON**, the addon will recommend these reactively (with consideration for things like incoming damage received and whether other defensive buffs are active).

You can also specify whether you'd like your defensive abilities to **Show Separately**, in the Defensives display.

![All displays shown, with Defensives and Interrupts blank.](https://i.imgur.com/I4avWYy.png)

Enabling **Show Defensives** with **Show Separately** will make defensive abilities appear in the leftmost Defensive display (which can be moved independently of other displays), if and when a defensive ability is recommended.