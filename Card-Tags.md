Cards can be tagged with arbitrary tags to keep track of flags on cards.

**As of Slay the Spire version 10-04-2018, the base game includes a card tag system. If you were using the BaseMod system, you will have to convert. The old BaseMod card tag system still works for backwards compatibility.**

To add a tag to a card, use `card.tags.add(TAG)`. <br/>
You can check if a card has a tag with `card.hasTag(TAG)`.

## Default Tags
Slay the Spire comes with some tags by default:
* `AbstractCard.CardTags.STRIKE`
  * A card tagged with this counts as a "Strike" for Perfected Strike.
  * Your basic Strike should be tagged with both `BASIC_STRIKE` and `STRIKE` if it is to work with Perfected Strike.
* `AbstractCard.CardTags.HEALING`
  * A card tagged with this cannot be randomly generated during combat. It's purpose is to avoid players stalling in battle to randomly generate healing.

BaseMod comes with some tags by default:
* `BaseModCardTags.BASIC_STRIKE`
  * A card tagged with this counts as a basic Strike card for events such as The Vampires and Back to Basics.
  * Your basic Strike should be tagged with both `BASIC_STRIKE` and `STRIKE` if it is to work with Perfected Strike.
* `BaseModCardTags.BASIC_DEFEND`
  * A card tagged with this counts as a basic Defend card for events such as Back to Basics.
* `BaseModCardTags.GREMLIN_MATCH`
  * A card tagged with this is added to the Gremlin Match Game event. A custom character **must** tag at least one card with this or the Gremlin Match Game event will crash.
* `BaseModCardTags.FORM`
  * A card tagged with this counts like Demon Form, Wraith Form, and Echo Form for the My True Form custom modifier.

```Java
public TestStrike()
{
    super(ID, NAME, IMG, COST, DESCRIPTION, CardType.ATTACK, CardColor.RED, CardRarity.RARE, CardTarget.ENEMY);

    tags.add(CardTags.STRIKE);
    tags.add(BaseModCardTags.BASIC_STRIKE);
    ...
}
```

## Custom Tags
You can define your own tags like so:
```Java
public class CustomTags
{
	@SpireEnum public static AbstractCard.CardTags MY_TAG;
	@SpireEnum public static AbstractCard.CardTags MY_OTHER_TAG;
	@SpireEnum public static AbstractCard.CardTags LOOK_AT_ME;
}
```