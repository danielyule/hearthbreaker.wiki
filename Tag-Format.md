# Tags
This tag format is loosely based around the [effect system for Focus](https://dl.dropboxusercontent.com/u/2989349/focus_data/CardData.json) and the [tag system of Fireplace](https://github.com/jleclanche/fireplace).

There are currently two types of tags: Auras and Effects.  Auras have a continuous effect, which is removed at a given event, or when the corresponding minion is removed.  Effects happen repeatedly at a given event until their associated minion is removed.

## Auras

Auras are tags that provide a continuous change to the affected objects.  As such, the change must be reversible, so it can be undone when the aura is removed.

Auras take the following form:

```json
{
     "action": Reversible Action,
     "selector": Selector,
     "until": Player Event (Optional)
}
```

`action` is any kind of [Reversible Action](#reversible-actions).  This action is performed on every object selected by `selector`

`selector` is any [Selector](#selectors).  Typically the selector should match the action.  So, if the action is [Draw](#draw) then the selector should be a [Player Selector](#player-selectors).  If the action is [Increase Health](#increase-health) then the selector should be a [Minion Selector](#minion-selectors).

`until` is an optional [Player Event](#player-events) that dictates when the aura should be removed.  This should be included for any aura that is attached to a player (such as a card mana change aura) but should not be included for any aura that is attached to a minion.

## Effects

An effect is a tag which performs an action each time an event occurs.

```json
{
    "when": Event,
    "action": Action,
    "selector": Selector
```

`when` is an [Event](#events) that dictates when the effect occurs.

`action` is any kind of [Action](#actions) that specifies what will happen when the effect is triggered.

`selector` is a [Selector](#selectors) that indicates which objects the action should happen to.  Like for auras, the selector should match the action.

# Actions

An action is some kind of change that happens to an object.  There are two types of actions: [Permanent Actions](#permanent-actions) and [Reversible Actions](#reversible-actions), although they are not represented differently in the serialization format.

All actions have a `name` that dictates what the action is.  Some actions also have properties which inform how the action is performed.  For example, [Heal](#heal) has the `amount` property that dictates how many health points to heal the target.

## Permanent Actions

Permanent actions change the state of the game in some way that cannot be undone (for example, [killing](#kill) a character or [drawing](#draw) a card.

### Summon

Summon will cause a new minion to be added to the board, so long as there are fewer than 7 minions already on the board.

```json
{
    "name": "summon",
    "card": String
}
```

`card` is a string that gives the name of the card to summon.

### Draw

Draw causes the player to draw a new card from the deck.  This will cause the card to be destroyed if the player already has 10 cards in hand, and will cause the player to take fatigue damage if their deck is empty.

```json
{
    "name": "draw"
}
```

### Kill

Kills a character

```json
{
    "name": "kill"
}
```

### Heal

Heals a character.  A character cannot be healed past its maximum health.

```json
{
    "name": "heal",
    "amount": Positive Integer
}
```

`amount` is how much the character should be healed by.  Should always be positive.


### Freeze

Freeze causes a character to give up one turn of movement.

```json
{
    "name": "freeze"
}
```

### Give

Gives an aura to its target.  For example, Young Priestess gives a +1 health aura to a random friendly minion at the end of its player's turn.

```json
{
    "name": "give",
    "aura": Aura
}
```

`aura` is an [Aura](#aura) that will affect the targeted character.  The action for a Young Priestess, as above would look like

```json
{
    "name": "give",
    "aura": {
        "action": {
            "name": "change_health",
            "amount": 1
        },
        "selector": {
            "name": "self"
        }
    }
}
```
At the end of a turn, the randomly targeted minion would have that aura applied.

### Take

Take is the opposite of [give](#give).  It will remove its associated aura from its target.  In HearthBreaker, this is only used to remove stealth from minions when Conceal expires, but may have other uses.  It will remove at most one aura whose serialization exactly matches `aura`'s.

```json
{
    "name": "take",
    "aura": aura
}
```

`aura` is an [aura](#aura) that will be removed, if present, from the given target. 

## Reversible Actions

Reversible actions are those which can be undone.  These are essentially status changes.  For example, giving a minion stealth can be undone, as can changing the mana cost of a card or set of cards.

### Mana Change
Mana change is an action which will change the mana cost for some cards.  The amount to change the mana by, what the minimum mana resulting from this change can be, and the type of cards affected are all properties that can be changed.

 ```json
{
    "name": "mana_change",
    "amount": Integer,
    "minimum": Integer,
    "card_selector": Card Selector,
}
```

`amount` is an integer specifying the change in mana.  A positive number will cause the mana cost to go up, a negative number will cause it to go down, although it will not go lower than `minimum`

`minimum` is the lowest that the mana cost for a card affected by this change can go.  Is almost always 0.

`card_selector` is a [Card Selector](#card-selectors) that dictates which cards are affected by this change.


### Change Attack

Change attack modifies the character's attack value.

```json
{
     "name": "change_attack",
     "amount": Integer
}
```

`amount` is an integer, positive or negative, that specifies how much to change the attack by.  If positive, the attack will increase, if negative, it will decrease.

### Change Health

Changes the character's health.  This affects the character's maximum health and sometimes its actual health as well.

An increase in health will change both its max health and actual health by the same amount.  However, when the change is undone, only the max health will be decreased, unless the max health is now below actual health, in which case the actual health will be changed to whatever the new max health is.

A decrease in health will change only the max health, unless the max health is below actual health, in which case the actual health will be changed to whatever the new max health is.  When the change is undone, only the max health is increased, unless the max health and the actual health were equal, in which case both are.

```json
{
     "name": "change_health",
     "amount": Integer
}
```

`amount` is an integer, positive or negative, that specifies how much to change the health by.  If positive, the health will increase, if negative, it will decrease.

# Events

## Player Events

## Minion Events

# Selectors

# Conditions