# Description
Static class that contains method to calculate hand in a poker game.

# Usage Example
```
var setOfCards = [
   new(CardType.Ten, CardShape.Spade), 
   new(CardType.Jack, CardShape.Spade),
   new(CardType.Queen, CardShape.Spade),
   new(CardType.King, CardShape.Spade),
   new(CardType.Ace, CardShape.Spade),
];
var result = PokerHandCalculator.Calculate(setOfCards);
// result is PokerHandResult.RoyalFlush
```

# Methods
`public static PokerHandResult Calculate(IEnumerable<Card> cards)`

Calculates result of set of cards in a poker game.

# Parameters
`IEnumerable<Card> cards`

Set of 5 cards. In case of other count provided, exception is thrown.

# Exceptions
`ArgumentNullException`

When parameter `cards` is null.

`ArgumentException`

Incorrect that is incorrect number of cards or illegal set (5 queens is impossible in legal game of poker).

