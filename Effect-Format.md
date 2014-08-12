# Effect Serialization Format

Effects can be serialized in a JSON format.  This is loosely based around the [effect system for Focus](https://dl.dropboxusercontent.com/u/2989349/focus_data/CardData.json).

Each effect object has only one required attribute: `action`.  This attribute determines what other properties the object will have.  We iterate through them here:

## Grow

```javascript
{
    "action": "grow",
    "when": "death" | "played" | "damaged" | "turn_ended",
    "filter": "self" | "spell" | "secret" | "card" | "minion" | "beast" | "murloc" | "demon" | "dragon" | "totem",
    "attack": Integer,
    "health": Integer,
    "players": "friendly" | "enemy" | "both"
    
}
```

Grow will cause the affected minion to gain attack or health when a certain event occurs.

`when` specifies what event will cause the minion to grow

`filter` gives a condition for when the growth should take place.  The precise meaning depends on `when`:

 * For **"death"**, it specifies what died.  Valid values are `"minion"`, `"beast"`, `"murloc"`, `"demon"`, `"dragon"` and `"totem"`.
 * For **"played"** it specifies what type of card was played.  Valid values are `"spell"`, `"secret"`, `"card"`, `"minion"`, `"beast"`, `"murloc"`, `"demon"`, `"dragon"` and `"totem"`.
 * For **"damaged"** it specifies what type of minion was damaged.  Valid values are ` "self"`, `"minion"`, `"beast"`, `"murloc"`, `"demon"`, `"dragon"` and `"totem"`.
 * For **"turn_ended"** it specifies what must be present in order to grow.  `null`, `"secret"`, `"minion"`, `"beast"`, `"murloc"`, `"demon"`, `"dragon"` and `"totem"`.

`attack` and `health` specify how much the attack and health of the affected minion should grow.

`player` specifies which player should be checked for the condition in `filter`.
