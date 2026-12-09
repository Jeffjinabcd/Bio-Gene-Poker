# Off by Default: Eukaryotic Gene Regulation Project

2–4 Players | Standard 52-Card Deck + 2 Jokers | Goal: First gene to 3 mRNA win

## 1. Setup & Suits

Each player represents one gene in the same liver cell and claims a suit. Only Activators (2-8) belong to a specific suit; all the other cards represent shared cellular machinery, and can work for any gene.

List of Suits:

- Diamonds: Sugar making gene (Glucagon)
- Hearts: Sugar storing gene (Insulin)
- Clubs: Drug cleanup gene
- Spades Infection response gene

Setup:

Shuffle all the cards (54), and deal 5 cards to each player. Place the rest of the deck in the middle face down as the drawing pile, and flip 1 card face up to start the discard pile.

## 2. Card Refrence:

| Card Number/Rank | Cell Role | Effect |
|---|---|---|
| Queen | HAT (Chromatin) | Opens the chromatin. Must be played first to allow other cards to be placed on your gene. |
| 10 | GTFs (Promoter) | Basal gene (1 of 2 required). |
| Ace | RNA II (Promoter) | Basal gene (1 or 2 required). |
| 2-5 | Activator A (Enhancer) | Binds enhancer to gene (1 of 2 required). Must match your suit. |
| 6-8 | Activator B (Enhancer) | Binds enhancer to gene (1 of 2 required). Must match your suit. |
| King | Mediator (Optional bonus) | Loops enhancer to promoter; grants +1 bonus mRNA when your gene activates. |
| 9 | Insulator (Defense) | Place on your gene (limit 1). Blocks and discards the next Jack or Joker played on you. |
| Jack | HDAC / Repressor (Attack) | Play on an opponent’s gene to discard it’s Queen (HDAC) or on one Activator. |
| Joker | DNA Methylation (Slience) | Play on an opponent’s gene to lock it (cannot transcribe or receive new cards). To remove, discard two cards from your hand; this uses both of your plays for that turn. |

## 3. Turn structure

1. **Draw:** Take one card from the draw pile, the top of the discard pile, or the current signal card.
2. **Play (up to 2 cards):** Build your gene, place an insulator, or play an attack card on an opponent.
3. **Discard:** Discard back to 5 card hand.
4. **Flip the Signal:** Turn over the top card of the draw pile, and put the previous signal card under the discard pile if nobody took it.

## 4. Resolving the Signal Flip

A gene is ready when it has a Queen + 10 + Ace + correct suit 2-5 + correct suit 6-8 (plus optional K) and has no Joker on it.

- **2-8 or Jocker - Quiet:** No signal arrives, and all genes remain off.
- **9, 10, Jack, Queen, King, or Ace - Pathway Signal:** Every ready gene matching the signal flip card’s suit activates immediately (doesn’t matter who’s turn it is):
  - Scores 1 mRNA (or 2 mRNA if K is attached).
  - Discard both Activators as the signal passes, but keeps Queen, 10, Ace, and King on your gene.
