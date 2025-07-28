**Battle Patch Notes**

When adding new custom items to enemy drops via `Battle Patch` you can only have 2 drops total. No idea why this is a limitation, but it is.

`WinItems: 25020 25007 255 255` - The 1st two items are the only ones that will drop, you notate the last two with `255` because that is a "blank" entry, so nothing will drop there.

`WinItemRates: 256 256 0 0` - The item drop rate chances are here. `256 = 100%` chance to drop, `128 = 50%` and so on and so forth. The last two entries won't matter since only 2 drops can happen anyways.

In Hades Workshop, you can't have enemies apply new custom status effects, so you have to do this via a couple different places.