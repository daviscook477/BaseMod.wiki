```Java
@Override
public String getTitle(PlayerClass playerClass) {}
```
Should return class name as it appears next to your player name in game

```Java
@Override
public Color getCardColor() {}
```
Should return any color object

```Java
@Override
public AbstractCard getStartCardForEvent() {}
```
Should return an instance of whatever basic rarity card you want to appear in the "gremlin match" event.

```Java
@Override
public Color getCardTrailColor() {}
```
Should return a color object to be used to color the trail of moving cards

```Java
@Override
public int getAscensionMaxHPLoss() {}
```
Should return how much HP your maximum HP reduces by when starting a run at ascension 14 or higher. (ironclad loses 5, defect and silent lose 4 hp respectively)

```Java
@Override
public BitmapFont getEnergyNumFont() {}
```
Should return a BitmapFont object that you can use to customize how your energy is displayed from within the energy orb

```Java
@Override
public void doCharSelectScreenSelectEffect() {}
```
Method is called when your character's button is clicked within the character select screen. Example pulled from ironclad:
```Java
CardCrawlGame.sound.playA("ATTACK_HEAVY", MathUtils.random(-0.2f, 0.2f));
CardCrawlGame.screenShake.shake(ScreenShake.ShakeIntensity.MED, ScreenShake.ShakeDur.SHORT, true);
```

```Java
@Override
public String getCustomModeCharacterButtonSoundKey() {}
```
Should return a String to act as a key for what sound effect plays when you click a character button from within the custom mods screen. Key points at hashmap `CardCrawlGame.sound.map`.

```Java
@Override
public String getLocalizedCharacterName() {}
```
Should return class name as it appears in run history screen.

```Java
@Override
public AbstractPlayer newInstance() {}
```
Should return a new instance of your character, sending this.name as its name parameter.

```Java
@Override
public ArrayList<String> getStartingDeck() {}, public ArrayList<String> getStartingRelics() {}
```
Functions the same as before, but methods are no longer static.

```Java
@Override
public CharSelectInfo getLoadout() {}
```
Method is no longer static, and should call "this" instead of your class enum for its 8th parameter.

Inside main mod class:
`BaseMod.addCharacter` has new parameters. Now needs an instance of the class you're adding, the card color enum, the file path to character button, file path to character portrait, and your custom class enum.
Example:
```Java
BaseMod.addCharacter(
    new MyCustomCharacter(CardCrawlGame.playerName),
    MyCardColorEnum.CHARACTER_COLOR,
    PATH_TO_CHAR_BUTTON,
    PATH_TO_CHAR_PORTRAIT,
    MyCharacterEnum.CHARACTER_CLASS
);
```