# Introduction

Welcome to the High/Low Card Game! This is a simple text-based card game where you'll be guessing whether the next card drawn from a shuffled deck is higher or lower than the current card. The game will continue until you decide to exit or when there are no more cards left in the deck.

# Running

## Prerequisites and Installation

This assumes that you will that you have Python 3 installed. To run the game you can do so by cloning the repository and writing a game file (shown below) in the same directory as the file `high_low.py`. Alternatively, you could download the experimental pip package and help me improve it use the following `pip install git+https://git@github.com/tkmaseleme/anansi#egg=anansi`.

the game code should look like this:

```
from anansi import HighLow()

game = HighLow()
game.play()
```
And that's it.

