# Constructor
`CustomCard(String id, String name, String img, int cost, String rawDescription, CardType type, CardColor color, CardRarity rarity, CardTarget target, int cardPool)`
* `id` - the card id
* `name` - the name of the card
* `img` - the path to the img for this card (image path starts at the root of your `jar`)
* `cost` - the energy cost of the card
* `rawDescription` - the description for the card
* `type` - the card type, e.g. `ATTACK`, `SKILL`, `POWER`
* `color` - the color of the card; base game options are `RED`, `GREEN`, `COLORLESS`, `CURSE`, `STATUS` however you can use custom colors here too
* `rarity` - the card rarity, e.g. `COMMON`, `UNCOMMON`, `RARE`
* `target` - the type of target for the card, e.g. does it target `ENEMY`, `ALL_ENEMIES`, `SELF`, etc...
* `cardPool` - the card pool (this actually does nothing but the game requires it so just set it to `1`)

# Registering
* `BaseMod.addCard(AbstractCard card)` (note: `CustomCard` extends `AbstractCard`).
* `BaseMod.removeCard(AbstractCard card)` removes a card from the game (note: removing a card used by an event is currently untested/undefined behavior)