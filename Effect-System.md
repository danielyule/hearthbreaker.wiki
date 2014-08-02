# Phase 2 Effect Proposal

The effect system will be a large the way cards work.  However, it will not require a complete rewrite of everything, just the use() method of basically every card.

Every card gives a list of its effects (deal damage, summon minion, etc.)  Every possible effect in the game is represented as a class with the following structure:

```
Effect {
      name: string
      selector: Selector
      apply: method
      unapply: method
}
```

A selector is a function of the form

```
Selector (effect, game, player, target=None, minion=None)
```

This function will apply the effect in an appropriate manner.  Types of selectors include

* AoE (with subclasses for various types (enemy, friendly, enemy_minions, friendly_minions, all_minions, all) )
* target (applies the effect only to the target character)
* self (applies the effect to the specified minion (used for effects on minions that have just been played)
* random selection (with subclasses for 1 and 2)
* random spell damage(with subclasses for 1, 2, 3, and 8.  The selector will change the number of targets based on the player's spell damage)
* TargetAndAoE (used for swipe)

etc

So, cards will no longer override the use() method, they will just provide a list of effects which the built in use() method will apply.  For example:


```python
class Flamestrike(Card):
    def __init__(self):
        super().__init__("Flamestrike", 7, CHARACTER_CLASS.MAGE, CARD_RARITY.COMMON, 
                         effects=[DamageEffect(amount=4,selector=EnemyMinionAoE)]
```

or

```python
class MultiShot(Card):
    def __init__(self):
        super().__init__("Multi-Shot", 4, CHARACTER_CLASS.HUNTER, CARD_RARITY.FREE,
                         effects=[KillEffect(selector=TwoRandomTargets)]
```

For minions, something similar:

```python
class WarsongCommander(MinionCard):
    def __init__(self):
        super().__init__("Warsong Commander", 3, CHARACTER_CLASS.WARRIOR, CARD_RARITY.FREE)

    def create_minion(self, player):
        return Minion(2, 3, effects=[GiveBoardCharge(minion_filter=lambda m : m.calculate_attack() <= 3, selector=SelfSelector)])

```

This allows AI writers to reason about cards.  By examining the effects array, the Ai can determine what kind of card it is, allowing for weighting cards without having to play them first.

This approach has the disadvantage of being a lot of work, and also possibly not being as clear as the current  code, which is much more direct.