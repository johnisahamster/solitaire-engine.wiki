Acts as a data struct for basic deck operations.

## Definition
`public class DeckModel`

## Constructors
| Interface | Description |
|---|---|
| DeckModel(cards: Array\<CardModel>) | Initializes a new instance of DeckModel from an array of CardModels. In most cases you should not use this method. Refer to "DeckModel.newDeck()". |

## Methods
| Interface | Description |
|---|---|
| static newDeck(isShuffled: boolean?) : DeckModel | Creates a new instance of DeckModel with face-down CardModels. Use isShuffled to shuffle the deck. Deck is unshuffled by default. Returns the new instance of DeckModel. |
| shuffleDeck() : DeckModel | Shuffles the CardModels in the DeckModel instance. Returns the DeckModel instance. |
| pop() : CardModel \| undefined | Takes the top CardModel out of the DeckModel and returns it. Returns undefined if the DeckModel is empty. |
| split(N: number) : Array\<CardModel> \| undefined | Splits the current DeckModel instance. The first N CardModels are returned. The current DeckModel instance keeps the remaining CardModels. Returns undefined if N > the DeckModel instance's count() value. |
| push(card: CardModel) : DeckModel | Adds a CardModel to the top of the top of the DeckModel instance. Returns the DeckModel instance. |
| pushMany(cards: Array\<CardModel>) : DeckModel | Adds multiple CardModels to the top of the DeckModel instance. Returns the DeckModel instance. |
| count() : number | Returns the number of CardModels within the DeckModel instance. |

## Examples

Shuffling:
```TS
//create an unshuffled deck
const deckModel : DeckModel = DeckModel.newDeck(false); 

//get the top card from the deck (Ace of Diamonds)
const cardModel1 : CardModel = deckModel.pop(); 
console.log(cardModel1.getSuit(), cardModel1.getValue()); //Diamonds, 1

//shuffle the deck and get the top card
deckModel.shuffleDeck();
const cardModel2 : CardModel = deckModel.pop(); 
console.log(cardModel2.getSuit(), cardModel2.getValue()); //???
```

Updating:
```TS
//create an unshuffled deck
const deckModel1 : DeckModel = DeckModel.newDeck(false); 
console.log(deckModel1.count()); //52

//separate the deck into halves
const deckModel2 : DeckModel = new DeckModel(deckModel1.split(14));
console.log(deckModel1.count()); //38
console.log(deckModel2.count()); //14

//split the deck
deckModel1.pushMany(deckModel1.split(12));
console.log(deckModel1.count()); //38

//add a card
deckModel1.push(new CardModel()); //adds a random face-down card
console.log(deckModel1.count()); //39
```