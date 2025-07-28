I'm going to be sharing tons of random bits of information I've learned while creating my **Ferny Fantasy IX** gameplay overhaul mod. From creating new status effects, adding new icons to the game, and full on coding enemy AI.

**Field Script for adding custom new items to treasure chests and events:**

`AddItem( ConvertKeyItemId(X), 1 )` - Adds a new KEY ITEM, where X is the item ID in Hades Workshop.

`AddItem( ConvertRegularItemId(X), 1 )` - Adds a new REGULAR ITEM, where X is the item ID in Hades Workshop.

`SetTextVariable( 0, X)` - Used for the text popup window when receiving an item, where X is the item ID in Hades Workshop.
