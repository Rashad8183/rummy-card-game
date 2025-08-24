# Rummy
Card Game written in Python 
# Rummy Card Game

This project is a Python implementation of the card game Rummy. The program simulates a two-player game with a specific set of rules.

### **Rules**

- **Objective:** The goal is to form **four valid sets** from a 13-card hand: three sets of three cards (3x3) and one set of four cards (1x4).
- **Set Types:**
  - **Run:** A sequence of cards of the **same suit**.
    - **Example:** 4 of Hearts, 5 of Hearts, 6 of Hearts.
  - **Book:** Cards of the **same rank** but with **different suits**.
    - **Example:** 3 of Diamonds, 3 of Spades, 3 of Clubs.
- **Jokers:** A joker is a card randomly selected from the deck at the start of the game. All cards with the same rank as the selected joker are considered wild cards and can be used to complete any set.
- **Pure Run:** At least one of the runs you create **must be a pure run** (a run made without using a joker).
- **Gameplay:**
  - During a turn, a player can take a card from either the pile or the deck.
  - After taking a card, the player must discard one card to keep their hand at 13 cards.
  - A player can only have a maximum of 14 cards in their hand at any time.
- **Winning:** When a player has formed all their sets, they select the "close game" option and discard their excess card to win.
- **Card Ranks:** The card with Rank 10 is represented as Rank **T**.

### **How to Run**

To play the game, simply run the `rummy_final.py` file from your terminal:

```bash
python3 rummy_final.py
