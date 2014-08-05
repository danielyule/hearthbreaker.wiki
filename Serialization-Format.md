# Serialization Format

The following is proposal for a serialization format of the current board state of a game in Heartstone.  It makes no assumptions about the state of the game, (i.e. the game can be serialized or deserialized part of the way through a turn, or at the end or beginning of a turn).

The proposed format is a JSON based format.  In most cases it relies on standard Hearthstone Terminology, but a standard for effect names and descriptions will have to be agreed upon.

Some of the objects could possibly be merged into other objects, but are kept separate for discussion's sake.  Later on, they can be combined if necessary (i.e. Deck into an array instead of an array inside an object)

## Game Object
At the root is the game object, which consists solely of an array of two Player objects and an integer which gives the index of the player whose turn it is now:

```javascript
{
    "players": [Player, Player]
    "active_player": Integer
}
```

## Player Object
The Player object houses all information about a Player:

```javascript
{
    "hero": Hero,
    "deck": Deck,
    "hand": [Card, Card, ...],
    "secrets": [Secret, Secret, ...]
    "card_filters": [CardFilter, CardFilter, ...],
    "minions": [Minion, Minion, ...]
    "mana": Integer,
    "max_mana": Integer
}
```

## Hero Object
The Hero object refers to the avatar of the player in game:

```javascript
{
     "character": "Mage" | "Paladin" | "Druid" | ... ,
     "weapon": Weapon,
     "health": Integer,
     "attack": Integer,
     "immune": Boolean,
     "frozen_for": Integer,
     "windfury": Boolean,
     "used_windfury": Boolean,
     "already_attacked": Boolean
}
```

## Weapon Object
The Weapon object simply gives the name of the weapon and its stats.  Any effects (such as from Gladiator's Longbow) can be inferred from the weapon's name

```javascript
{
     "name": String,
     "attack": Integer,
     "durability": Integer
}
```
## Deck Object

The Deck object gives information about what cards are left in the deck.  It is an array of DeckCard objects:

```javascript
{
    "cards": [DeckCard, DeckCard,...]
}
```

A DeckCard object is simply the name of the card.  Currently, this does not record which cards have already gone by

```javascript
{
     "id": Integer
     "name": String
}
```

The `id` property must be unique across DeckCards and Cards.

## Card Object

The Card object gives information about a card currently in the Player's hand.

```javascript
{
     "name": String
     "id": Integer
}
```

The `id` property should be the same as when the card was still in the deck

## Secret Object

The Secret object states information about secrets that a player might have

```javascript
{
     "name": String
}
```

## CardFilter Object

The CardFilter object is designed to change the mana cost of one or more of the player's cards.  These filters are not generated as an aura effect by a minion on the board, but are generated as an effect (such as battlecry, deathrattle or a spell)  Examples include Frozen Trap, or Loatheb's Battlecry.

```javascript
{
     "ids_affected": [Integer, Integer,...],
     "mana_cost_change": Integer,
     "remove_on": "end_turn" | "card_played"
}
```

`ids_affected` is a list of integers corresponding to the IDs of the cards that are affected.  These can be either in the deck or in the player's hand.

`mana_cost_change` is how much the mana cost of the given cards should be affected.  Positive makes the cards cost more, and negative makes the cards cost less

`remove_on` specifies at what point the filter should be removed.  It can be removed either at the end of the turn of the player who the filter applies to, or cards can be removed when they are played.

## Minion Object

The Minion object represents a minion as placed on the board.

```javascript
{
    "name": String,
    "sequence_id": Integer,
    "health": Integer,
    "max_health": Integer,
    "attack": Integer,
    "stealth": Boolean,
    "taunt": Boolean,
    "divine_shield": Boolean,
    "spell_targetable": Boolean,
    "windfury": Boolean,
    "charge": Boolean,
    "exhausted": Boolean,
    "already_attacked": Boolean,
    "windfury_used": Boolean,
    "frozen_for": Integer,
    "immune": Boolean,
    "silenced": Boolean,
    "effects": [Effect, Effect, ...]
}
```