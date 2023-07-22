# Introduction 

This is a very simple version of the card game Blackjack, it is an early release of what I am hoping will be a library of functions that exist because of how niche they are. It was actually quite fun making this one, the concept seemed easy at first but it did take a significant amount of time to get it right the first time and to actually remember it.

# Running The Game

## Prerequisite

Install the package in a virtual environment or in the python environment by using the following command:
`pip install git+https://git@github.com/tkmaseleme/anansi#egg=anansi`. Once the package is installed, to play a normal Blackjack game create the `game.py` and run copy the following:

```
from anansi import BlackjackGame

game = BlackjackGame()
game.run()
``` 

## Game Rules
Blackjack is a popular casino card game where the goal is to have a hand value higher than the dealer's hand value without exceeding 21. Here are some basic rules of the game:

### Card Values:

* Numbered cards (2-10) have a value equal to their face value.
* Face cards (Jack, Queen, King) have a value of 10.
* Aces can have a value of 1 or 11, depending on which value would be more advantageous for the hand.

### Game Flow:

* At the start of each round, the player and the dealer are dealt two cards each.
* The player can choose to "hit" (draw another card) or "stand" (keep the current hand).
* If the player's hand value exceeds 21, they "bust" and lose the round.
* After the player's turn, the dealer will draw cards until their hand value is at least 17.
* If the dealer's hand value exceeds 21, the dealer busts and the player wins the round.
* If neither the player nor the dealer busts, the hand values are compared, and the one closest to 21 wins.

### Betting:

* Before each round, the player must place a bet using their available money.
* The minimum bet is $10, and the player cannot bet more money than they have.

### Saving and Loading:

* The game saves the player's data (name and money) to a file named "{name}_data.json".
* If the player's data file exists, the game will load the player's money from the file at the start.
* When the game ends or when the player chooses to quit, the player's money is saved back to the data file.

## Game Controls

During the player's turn, the game will prompt you with choices:

* "h" - Hit: Draw another card to add to your hand.
* "s" - Stand: Keep your current hand and end your turn.

