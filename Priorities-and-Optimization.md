### The information on this page is intended for power users who write new priorities or customize their priorities.  For the everyday user, you DO NOT need to import/revise the addon's default priorities.

In general, Hekili's priorities are translated or adapted from SimulationCraft to ensure that its recommendations will match up.  Some expressions and syntax are automatically translated at import, but other nuances may require manual editing.

## Translations

The following items must be manually translated before importing into the addon:

SimC Syntax | Addon Syntax | Reason
-- | -- | --
`target_if=[min:/max:/]condition,`<br>`if=other_condition` | With `min:` or `max:`<br>`cycle_targets=1,`<br>`if=(condition)&(other_condition)`<br><br>Without `min:` or `max:`<br>`cycle_targets=1,`<br>`if=other_condition` | Target selection involves a complicated system behind the scenes. Logic for target cycling must be built into the specialization itself, rather than the priority.<br><br>An important nuance is that a `target_if` condition that includes `max:` or `min:` will always end up selecting a target (even current target), but a `target_if` without `max`/`min` may fail for all targets and exclude them.<br><br>Example:<br>`target_if=debuff.flame_shock.refreshable,`<br>`if=time>0`<br>translates to<br>`cycle_targets=1,`<br>`if=(debuff.flame_shock.refreshable)&(time>0)`<br>...preserving both the `refreshable` *and* `time` requirements.<br><br>Example:<br>`target_if=min:debuff.flame_shock.remains,`<br>`if=time=0`<br>translates to<br>`cycle_targets=1,`<br>`if=time=0`<br>...because `min:debuff.flame_shock.remains` will not exclude any targets.<br><br>(Yes, weird.)