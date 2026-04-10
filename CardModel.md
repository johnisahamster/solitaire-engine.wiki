Contains information and methods relating to card data.

## Definition
`public class CardModel`

## Constructors
| Interface                                                           | Description                                                                                                                                                    |
|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CardModel()                                                         | Initializes a new face-down instance of CardModel with a random suit and number. In most cases you should not use this method. Refer to "DeckModel.newDeck()". |
| CardModel(faceDown: boolean?, suit: CardSuit?, number: CardNumber?) | Initializes a new instance of CardModel with the provided information. Any unfilled parameters default to base constructor.                                    |

## Methods
| Interface | Description |
|---|---|
| getSuit() : CardSuit | Returns the card suit of the card model instance. |
| getColour() : Colour | Returns the colour of the suit of the card model instance. |
| getNumber() : CardNumber | Returns the card number of the card model instance. |
| isFaceDown() : boolean | Returns whether the card is face-down. |
| isMoving() : boolean | Returns whether the card is marked as "moving". This method is used for drag/drop functionality. |
| getValue(aceHigh: boolean?, royalsTen: boolean?) : number | Returns a number value corresponding to the card number of the card model instance. The aceHigh and royalsTen parameters can be used to account for special game rules. "Ace High" means that ACE = 14. "Royals Ten" means that JACK, QUEEN, and KING = 10. By default, both rules are turned off. |
| flip() : CardModel | Toggles whether the card model instance is face-down. Returns the card model instance. |
| flipFaceDown() : CardModel | Sets the card model instance to be face-down. Returns the card model instance. |
| flipFaceUp() : CardModel | Sets the card model instance to not be face-down. Returns the card model instance. |
| startMoving() : CardModel | Marks the card as "moving". Returns the card model instance. This method is used for drag/drop functionality. |
| stopMoving() : CardModel | Marks the card as "not moving". Returns the card model instance. This method is used for drag/drop functionality. |

## Enumerators
### CardSuit
| Member   | Value      |
|----------|------------|
| Diamonds | "Diamonds" |
| Spades   | "Spades"   |
| Hearts   | "Hearts"   |
| Clubs    | "Clubs"    |
### CardNumber
| Member | Value |
|--------|-------|
| ACE    | 1     |
| TWO    | 2     |
| THREE  | 3     |
| FOUR   | 4     |
| FIVE   | 5     |
| SIX    | 6     |
| SEVEN  | 7     |
| EIGHT  | 8     |
| NINE   | 9     |
| TEN    | 10    |
| JACK   | 11    |
| QUEEN  | 12    |
| KING   | 13    |
### Colour
| Member   | Value      |
|----------|------------|
| Red | 0 |
| Black   | 1 |

## Examples

```TS
//create an unshuffled deck
const deckModel : DeckModel = DeckModel.newDeck(false); 

//get the top card from the deck (Ace of Diamonds)
const cardModel : CardModel = deckModel.pop(); 

//get the card value
console.log(cardModel.getSuit(), cardModel.getNumber()); //Diamonds, 1
console.log(cardModel.getSuit(), cardModel.getValue()); //Diamonds, 1
console.log(cardModel.getSuit(), cardModel.getValue(true, false)); //Diamonds, 14
console.log(cardModel.getSuit(), cardModel.getValue(true, true)); //Diamonds, 11

console.log(cardModel.getColour()); //0

//flip the card
console.log(cardModel.isFaceDown()); //true
cardModel.flip();
console.log(cardModel.isFaceDown()); //false
cardModel.flipFaceUp();
console.log(cardModel.isFaceDown()); //false
cardModel.flipFaceDown();
console.log(cardModel.isFaceDown()); //true
```