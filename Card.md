# Description
Represents card object described by two properties - its type and shape.

# Usage Example
```
var card = new Card(CardType.Ace, CardShape.Spade); // initializes Ace of Spades card
```

# Parameters
`CardType Type`

Type of a card.

`CardShape Shape`

Shape of a card.

# Plans for the future
Maybe `init` setter is not the best option here. `Private` setter could potentially allow for implementing some kind of `Transmute()` method.