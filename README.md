# Off by Default

A card game about eukaryotic gene expression for 2–4 players, played with a standard 52-card deck plus 2 jokers. Each player is one gene in the same liver cell. You build your gene's chromatin, promoter and enhancer, and then you wait: a fully built gene still turns on only when a card of its own suit is flipped as the signal. About 56% of flips are Quiet, and a given gene's signal comes about 1 time in 9. That is how the game shows that most genes are off most of the time.

**Full player manual:** [docs/manual.md](docs/manual.md)

**Printable player mat for the physical game:** [print/player-mat.pdf](print/player-mat.pdf). One US Letter page per player, black and white, with eight full-size card slots and the rules for each. Print at 100% (actual size).

## Play it

Open `index.html` in any browser. It is one self-contained file with no build step. The only outside resource is Google Fonts, which falls back to system fonts offline.

The screen is a card table seen from above. Each player has one side of the screen for their gene board and their hand, and the centre holds the draw pile, the discard pile, the last signal, the controls for the current turn, the expression timeline and the log. The layout follows the screen's shape: on a wide screen the left and right seats run the full height, and on a tall screen the top and bottom seats run the full width.

There are two views, chosen on the setup screen or with the **View** button in the bottom bar:

| View | How the device sits | What happens |
|---|---|---|
| **Flat table** | The laptop or tablet lies flat and players sit around it | Each side is turned to face the player sitting there, and the centre turns to face whoever's turn it is. |
| **Upright** | The screen stands up | Nothing is turned. Side seats run their gene parts and cards down the side. |

Seats never move in either view, and turns go counter-clockwise. The seat of the player who has to act glows, and a glowing edge on the centre points at them.

The setup screen offers a **Normal game** and an **Easy game**. In the easy game every player starts with a Queen already on their board, and you may play any number of cards each turn, hold up to 10 cards, and discard any you do not want. It uses two decks with no Jokers so the draw pile does not run dry; every card works the same otherwise.

Everyone's hand is face up by default. Tick **Hide hands** on the setup screen to keep hands private: each hand then stays face down until its player taps it on their turn, and Upright view shows a "pass the device" screen between turns.

Every move is a drag, with no action buttons: drag the draw pile, the top discard or the last signal card to your side to take it, a card onto your gene to place it, a J onto another gene's Q or activator (or a Joker onto another gene) to attack, cards onto your own methylated gene to pay for removing the tag, a card onto the discard pile to discard it, and the top of the draw pile onto the signal spot to flip the signal and end your turn. Tapping a card shows what it does and highlights where it can go. When you have nothing left that you can play, the signal flips by itself: a card flies from the draw pile, turns over in the air and lands on the signal spot. The result of each flip stays in a glowing box in the centre until the next flip.

The controls sit in a bar along the bottom that never turns: View, Card back, Show log, Full screen, Rules and New game. The log is hidden until you press Show log. To start a new game, hold the New game button for 4 seconds; the table fades to black with ?NEW GAME? on all four sides while an mRNA strand is transcribed from DNA, and letting go cancels. The log and the signal name the exact card involved, such as Q♠ or J♦.

## Colours

Each part has one colour, shown on its card and on the slot it goes in.

| Colour | Part | Why |
|---|---|---|
| Green | Q, HAT (acetylation) | Acetylated chromatin is open and active |
| Blue | 10, general transcription factors | The basal machinery at the promoter |
| Violet | A, RNA polymerase II | The enzyme that makes the mRNA |
| Gold | K, Mediator | The bridge between enhancer and promoter |
| Red | J, HDAC or repressor | Repression |
| Teal | 9, insulator | A boundary element |
| Grey | Joker, DNA methylation | Silenced DNA |
| The suit's own colour | 2–8, activators | Each pathway has its own activators |

The setup screen also offers five card backs, and the **Card back** button in the bottom bar cycles through them.

## Rules in short

- **Goal:** be the first gene to make 3 mRNA.
- **A gene is ready** when it has a Q (opens chromatin, must go first), a 10 and an A (the basal pair at the promoter), and one Activator A (2–5) plus one Activator B (6–8) of its own suit, and it is not methylated. A K (Mediator) is optional and makes the gene produce 2 mRNA instead of 1.
- **Your turn:** draw 1 card (pile or discard), play up to 2 cards, discard down to 5, then flip a signal card.
- **Signal flip:** 2–8 or a joker is Quiet. 9, 10, J, Q, K or A is a signal for that suit. Every ready gene of that suit is transcribed, then its two activators fall off.
- **Attacks:** J is HDAC (closes a gene's chromatin) or a repressor (knocks off an activator). A joker methylates a gene; removing it costs 2 cards and both plays. A 9 is an insulator that blocks the next attack on your gene.

Full rules are in [docs/rules.md](docs/rules.md). Where the analogy holds and where it breaks is in [docs/analogy.md](docs/analogy.md).

## Code

Everything is in `index.html`, inside one `<script>` block.

| Part | What it does |
|---|---|
| `SUITS`, `SYM`, `GENE`, `SIG` | Suit-to-gene and suit-to-signal labels |
| `role(card)` | Maps a card to its regulatory role, name and help text. This is the core rules table. |
| `ICON`, `cardHTML()`, `backHTML()` | Card faces and backs |
| `G` | Game state: deck, discard, players, turn, phase, plays, moments, log |
| `POS`, `ANG`, `seatOf()`, `facing()` | Which side of the table each player sits on, and which way things are turned |
| `render()`, `seatHTML()`, `centerHTML()`, `turnUI()` | Redraw the table from state |
| `cardActions()`, `doAct()`, `attack()` | Check and carry out plays |
| `signal()`, `showFlip()`, `endScreen()` | Signal flip, transcription, timeline and the win check |

## Known limits

- No save or resume. Refreshing the page ends the game.
- No computer opponents.
- With Hide hands on in Flat table view, everyone can still see the screen, so players need to look away while a hand is face up.
