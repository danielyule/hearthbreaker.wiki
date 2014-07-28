The effect system will completely change the way cards work.  However, it will not require a complete rewrite of everything, just the use() method of basically every card.

Every card gives a list of its effects (deal damage, summon minion, etc.)  Every possible effect in the game is represented as a class with the following structure:

```
Effect {
      selector: Selector
      apply: method
      unapply: method
```