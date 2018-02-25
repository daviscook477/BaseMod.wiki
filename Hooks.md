# Subscription Model

BaseMod uses a subscription model to handle hooks. If you want to receive a specific hook you `subscribeTo` it and if you want to stop receiving the event you `unsubscribeFrom` it.

## Subscription Example
* `BaseMod.subscribeTo...(this)`
* `BaseMod.unsubscribeFrom...(this)`

# List of Hooks

## Cards
* `void receivePostDraw(AbstractCard)` - After a card is drawn.
* `void receivePostExhaust(AbstractCard)` - After a card is exhausted.
* `void receiveCardUse(AbstractCard)` - Directly after a card is used (can be used to add additional functionality to cards on use).

## Energy
* `void receivePostEnergyRecharge()` - At the start of every player turn, after energy has recharged.

## Rendering
* `void receiveRender(SpriteBatch)` - Under tips and the cursor, above everything else.
* `void receivePostRender(SpriteBatch)` - Above everything.

## Gameplay
* `void receivePostInitialize()` - One time only, at the end of `CardCrawlGame.initialize()`.
* `void receivePostDungeonInitialize()` - After dungeon initialization completes.
* `boolean receiveStartAct()` - After a new act is started.
* `boolean receivePostCampfire()` - After a campfire action is performed. Returning false will allow another action to be performed.
* `void receivePreStartGame()` - When starting a new game, before generating/loading the player.
* `void receiveStartGame()` - When starting a new game or continuing, after generating/loading the player and before dungeon generation.
* `void receivePreUpdate()` - Immediately after input is read.
* `void receivePostUpdate()` - Immediately before input is disposed.

## Starting Deck / Relics
* `boolean receivePostCreateStartingDeck(cardsToAdd)` - Immediately after the character's starting deck is created. Returning true will remove all the cards from the default starting deck. Add the cards you want to be in the starting deck to `cardsToAdd`.
* `boolean receievePostCreateStartingRelics(relicsToAdd)` - Immediately after the character's starting relics are created. Returning true will remove all the default relics from the player. Add the relics you want to be in the starting deck to `relicsToAdd`.

## Shop
* `void receivePostCreateShopRelics(relics, sceenInstance)` - Immediately after the shop generates its relics. Modifying `relics` will change the relics in the shop. `screenInstance` is an instance of the `ShopScreen`.
* `void receivePostCreateShopPotions(potions, screenInstance)` - Immediately after the shop generates its potions. Modifying `potions` will change the potions in the shop. `screenInstance` is an instance of the `ShopScreen`.

## Custom Content

### Cards
* `void receiveEditCards` - When you should register any cards to add or remove with `BaseMod.addCard` and `BaseMod.removeCard`. Do **NOT** initialize any cards or register any cards to add or remove outside of this handler. Slay the Spire needs some things to be done in certain orders and this handler ensures that happens correctly. Note that removing any cards involved in game events is **undefined behavior** currently.
* `void addCard(AbstractCard c)` - Adds a card to the game
* `void removeCard(String cardID, String color)` - Removes a card from the game by card ID and card color (color options are `RED`, `GREEN`, `COLORLESS`, `STATUS`, `CURSE`)

### Relics