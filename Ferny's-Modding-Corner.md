I'm going to be sharing tons of random bits of information I've learned while creating my **Ferny Fantasy IX** gameplay overhaul mod. From creating new status effects, adding new icons to the game, and full on coding enemy AI.

## **Field Script for adding custom new items to treasure chests and events:**

`AddItem( ConvertKeyItemId(X), 1 )` - Adds a new KEY ITEM, where X is the item ID in Hades Workshop.

`AddItem( ConvertRegularItemId(X), 1 )` - Adds a new REGULAR ITEM, where X is the item ID in Hades Workshop.

`SetTextVariable( 0, X)` - Used for the text popup window for base game items when receiving an item, where X is the item ID in Hades Workshop.

`SetTextVariable( 0, ConvertRegularItemId(X) )` - Used for the text popup window for custom items when receiving an item, where X is the item ID in Hades Workshop.

## **Battle Patch - Stealable Items and Enemy Item Drops**
[Battle Patch Wiki](https://github.com/Albeoris/Memoria/wiki/Battle-Patch)

When adding new custom items to enemy drops via `Battle Patch` you can only have 2 drops total. No idea why this is a limitation, but it is.

`WinItems: 25020 25007 255 255` - The 1st two items are the only ones that will drop, you notate the last two with `255` because that is a "blank" entry, so nothing will drop there.

`WinItemRates: 256 256 0 0` - The item drop rate chances are here. `256 = 100%` chance to drop, `128 = 50%` and so on and so forth. The last two entries won't matter since only 2 drops can happen anyways.

Here is an example of stealable items. From LEFT to RIGHT, the RIGHT entry is the most "Rare" item. The `255` is a "blank" entry, which means there is no item there. `256 = 100%` chance to steal the item `25023`. The `0` entries means there is zero chance to steal because there is no item in that slot.
StealItems: 255 255 255 25023
StealItemRates: 0 0 0 256

## **Battle Patch - Adding CUSTOM STATUS effects to enemy attacks**

In Hades Workshop, you can't have enemies apply new custom status effects, so you have to do this via the `Battle Patch`. 

* First, you must create the status effect: [Status Effect Modding Wiki](https://github.com/Albeoris/Memoria/wiki/Modding-status-effects) 
* Second, you add the status effect to the `StatusSets.csv`
* Third, you use the following code to attach the status effect to an enemy attack: `AddStatusNo: X` - where X is the ID of the status you added to the `StatusSets.csv`. For example, in the entry below, during the Black Waltz 2 fight (battle ID 294 in Hades Workshop), I made his `FIRE` spell, which is attack ID `0`, add a new custom status I created called `Burn`. `Burn` is ID# 1017 in `StatusSets.csv`.

`// Black Waltz II` < --- This is commented out by the //

`== Battle: 294 ==` <--- This is the Battle ID in Hades Workshop

`= Attack: 0 =` <--- This is the attack ID in Hades Workshop

`AddStatusNo: 1017` <--- This is the code that applies the status effect to his attack

Do note - you must set the `ACCURACY` of the status being applied like any other status effect in Hades Workshop. 

## **Ability Features - New Support Abilities**
WIP

## **Ability Features - Damage Scaling**
WIP

## **Ability Features - Custom Statuses**
[Ability Features Wiki](https://github.com/Albeoris/Memoria/wiki/Supporting-ability-features)

This is how you reference a `Custom Status` via Ability Features: `BattleStatus_CustomStatusX` - where X is the ID of the custom status.

`CheckAnyStatus(TargetCurrentStatus, BattleStatus_CustomStatus24)` - Checks to see if the TARGET is currently inflicted with _CustomStatus24_.

`CheckAnyStatus(CasterCurrentStatus, BattleStatus_CustomStatus22)` - Checks to see if the CASTER is currently inflicted with _CustomStatus22_.

`RemoveStatuses(TargetCurrentStatus, BattleStatus_Shell, BattleStatus_CustomStatus15)` - Removes _Shell_ and _CustomStatus15 _from the TARGET.

`CombineStatuses(TargetCurrentStatus, BattleStatus_Regen, BattleStatus_CustomStatus5)` - Applies _Regen_ and _CustomStatus5_ to the TARGET.

`TargetCurrentStatus` and `CasterCurrentStatus` are interchangeable in these examples, depending on if you are trying to apply the status to the CASTER or your TARGET.

## **Battle Effects - "Quickfill" the ATB**
You must have prior knowledge in editing battle effect scripts and using the Memoria.dll compiler. In `Ferny Fantasy IX` I made it so that certain actions didn't fully delete the ATB Gauge, but rather, set it back to a certain amount after the action was taken. This is the code to do so:
```_v.Target.ChangeRow();
      if ((_v.Command.AbilityId == (BattleAbilityId)X) && _v.Command.IsATBCommand) //  Where X is the ID of the ability
      {
            _v.Caster.AddDelayedModifier(
            caster => caster.CurrentAtb >= caster.MaximumAtb,
            caster =>
      {
            if (!caster.IsUnderAnyStatus(BattleStatusConst.StopAtb) && caster.CurrentAtb < caster.MaximumAtb * 50 / 100)
            caster.CurrentAtb += (Int16)(caster.MaximumAtb * 50 / 100); // 50 / 100 means 50% of the ATB gauge is filled. 70 / 100 would mean 70% 
      }
    );
}```