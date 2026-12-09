# Off by Default: game manual (web version)

Play it at https://jeffjinabcd.github.io/Bio-Gene-Poker/

This manual describes the web game exactly as it plays now. The rules with their biology are in [rules.md](rules.md). A printable mat for playing with real cards is in [../print/player-mat.pdf](../print/player-mat.pdf).

## 1. The idea in one minute

- 2 to 4 players share one screen. Each player owns one suit.
- You fill the slots on your board until you are **ready**.
- At the end of every turn one card is flipped as the **signal**. If it calls your suit while you are ready, you score.
- First player to **3 points (mRNA)** wins.

Most flips call nobody, so most of the time nothing scores. That is the point of the name.

| Suit | Player's gene | Default name |
|---|---|---|
| ♦ Diamonds | Sugar-making gene | Eric |
| ♥ Hearts | Sugar-storing gene | Eirc |
| ♣ Clubs | Drug-cleanup gene | Erric |
| ♠ Spades | Infection-response gene | Ericc |

## 2. Setup screen

| Choice | What it does |
|---|---|
| Names | Clear a name to leave that suit out. You need at least 2 players. |
| **Flat table** | The laptop lies flat. Each side of the screen is turned to face the player sitting there, and the centre turns to face whoever's turn it is. |
| **Upright** | Everything reads the normal way up. |
| **Normal game** / **Easy game** | See section 8. |
| Card back | Five designs. You can also change it during play. |
| Hide hands | Off by default, so every hand is face up. If ticked, a hand stays face down until its owner taps it on their turn, and Upright view shows a "pass the device" screen between turns. |

Your choices are remembered for next time.

## 3. The table

- **Seats never move.** Turn order is counter-clockwise: bottom, right, top, left. With 2 players they sit bottom and top; with 3, bottom, right and top.
- **Whose turn it is:** that player's whole panel pulses in their colour, and a glowing bar on the edge of the centre points at them.
- **Each player's panel** shows their name, their points (● ● ●), a one-line status, their 8 board slots and their hand.
- **The centre** holds three piles (draw pile, signal, discard), the current step and a small hint, the result of the last flip, and a timeline of every flip so far.
- **The bottom bar** never turns: View, Card back, Show log, Full screen, Rules, and Hold for new game.

Status line meanings:

| Status | Meaning |
|---|---|
| Off · chromatin closed | No Queen yet. Nothing else can be placed. |
| Off · still building | Queen is down but something is missing. |
| Ready · waiting for a ♦ signal | All five needed slots are full. You score if your suit is called. |
| Silenced · methylated | A Joker is on you. You cannot score or build. |
| · insulated | You have a 9 shield in place. |

## 4. Your board

You need the first five slots full to be ready.

| Slot | Card that goes there | Printed name | Notes |
|---|---|---|---|
| Q | any Queen | HAT | Must be placed first. |
| 10 | any 10 | TFIID | |
| A | any Ace | Pol II | |
| Act. A | 2, 3, 4 or 5 **of your suit** | Activator A | |
| Act. B | 6, 7 or 8 **of your suit** | Activator B | |
| K | any King | Mediator | Optional. Doubles a score from 1 to 2. |
| 9 | any 9 | Insulator | Optional shield. Blocks one attack, then is used up. |
| ★ | (an opponent's Joker) | Methyl | Shows when you are silenced. |

A 2–8 of another player's suit is useless to you. Hold it to keep it from them, or discard it.

## 5. Your turn

1. **Draw one card.** Three cards glow; drag one to your side:
   - the face-down **draw pile**,
   - the top of the **discard** (what the last player threw away),
   - the **signal card** (what the last player flipped).
2. **Play up to 2 cards.** Place on your own board or attack (section 6).
3. **Discard down to 5.** Only if you hold more than 5.
4. **Flip the signal.** This ends your turn.

**Auto flip:** if you hold 5 or fewer cards and nothing in your hand can be played anywhere, the draw pile lifts and the signal flips by itself after about a second and a half. If you could still play something but want to stop, drag the top of the draw pile onto the signal spot yourself.

### The signal

A card flies from the draw pile, turns over in the air and lands on the signal spot.

| Card flipped | Result |
|---|---|
| 2–8, or a Joker | **Quiet.** Nothing happens. |
| 9, 10, J, Q, K or A | That card's **suit is called**. If its owner is ready they score 1 point (2 with a King). If not, they miss it. |

- Anyone's flip can score for you; it does not have to be your own turn.
- After you score, your Act. A and Act. B cards are removed. Your Q, 10, A and K stay. You need two new suit cards to be ready again.
- The result stays in the glowing box in the centre until the next flip: green when someone scored, the suit's colour for a miss, grey for Quiet.

The signal card stays on its own spot, between the draw pile and the discard, so the next player can choose it or the real discard. If nobody takes it, it slides under the discard pile at the next flip. The suit cards removed after a score also go to the bottom of the discard pile.

## 6. Attacks and defence

Each attack uses one of your plays.

| Card | Drag it onto | Effect |
|---|---|---|
| **J** | an opponent's filled **Q** slot | Removes their Queen, which is shuffled back into the draw pile. Their board is locked until they place another Queen; their other cards stay. |
| **J** | an opponent's filled **Act. A** or **Act. B** slot | Removes that one card to the discard pile. |
| **Joker ★** | an opponent's board | Silences them. They cannot score or build until they pay. |
| **9** | your own board | Shield. The next J or Joker aimed at you is cancelled, and both cards go to the bottom of the discard pile. One 9 at a time. |

A used J always goes to the bottom of the discard pile, so the next player cannot pick it straight back up.

**Removing a Joker from yourself:** on one turn, drag 2 cards from your hand onto your own board. That uses both of your plays, so you need 2 plays and at least 2 cards. The Joker and both cards go to the discard pile.

## 7. How to move things

Everything is done by dragging, with mouse or finger. There are no action buttons.

| To do this | Drag |
|---|---|
| Draw | draw pile, discard or signal card → your side |
| Place a card | card → your board |
| Attack with a J | J → the opponent's Q or activator slot |
| Attack with a Joker | Joker → the opponent's board |
| Pay off a Joker | 2 cards, one at a time → your own board |
| Discard | card → discard pile |
| End your turn early | top of the draw pile → signal spot |

- **Tap a card** to read what it does in the corner of the centre. The places it can go are outlined in gold. Tap it again or press Esc to deselect.
- **Drop it in the wrong place** and a short message at the top says why.

## 8. Easy game

Chosen on the setup screen. The bottom bar shows "· Easy".

| | Normal | Easy |
|---|---|---|
| Start of the game | empty board | **a Queen of your suit already in slot Q** |
| Plays per turn | up to 2 | any number |
| Hand limit | 5 | 10 |
| Discarding | only when over the limit | also any time you like, for free |
| Jokers | 2 | none |
| Deck | 54 cards | two decks, 104 cards |
| Drawing | 1 card | 1 card |
| Target | 3 points | 3 points |

Every card does the same thing in both games, so a J can still remove your free Queen. Two decks are used so the draw pile does not run dry when nobody has to discard. Auto flip works the same way, using the 10-card limit.

## 9. The bottom bar

| Button | What it does |
|---|---|
| View | Switches between Flat table and Upright at any time. |
| Card back | Cycles through the five card backs. |
| Show log / Hide log | Shows or hides the list of everything that has happened. Hidden by default. |
| Full screen | Enters or leaves full screen. |
| Rules | Short rules summary. |
| Hold for new game | **Hold for 4 seconds.** The screen fades to black with ?NEW GAME? on all four sides while an mRNA strand is copied from DNA, then the picture shrinks to a small icon and the setup screen opens. Let go early to cancel. |

## 10. End of the game

The moment a player reaches 3 points the game stops and a results screen shows how many flips there were, how many were Quiet, and how often each player was "off". **See the board** closes it so you can look at the final table; **Play again** returns to setup.

## 11. Colours

Each part has one colour on its card and on its slot.

| Colour | Part |
|---|---|
| Green | Q · HAT |
| Blue | 10 · TFIID |
| Violet | A · Pol II |
| Gold | K · Mediator |
| Red | J · Repressor |
| Teal | 9 · Insulator |
| Grey | ★ · Methylation |
| The suit's own colour | 2–8 · Activators |

Player panels are a muted shade of their suit colour: orange ♦, pink ♥, teal ♣, violet ♠.

## 12. Quick tips

- Get a Queen down first; nothing else can be placed without it.
- Being ready is not enough. Stay ready until your suit comes up, so keep a 9 in place if you can.
- Save Jacks for an opponent who has just become ready.
- A King is worth it: two scoring flips with a King wins the game.

## 13. Known limits

- Dragging has been tested with a mouse and with simulated input, not on a real touchscreen.
- In Flat table view, when the centre turns to face a side player it becomes narrow, so the three piles are stacked in a column and drawn smaller.
- Moves need a pointer. There is no keyboard-only way to play.
- If the draw pile and discard are both empty, tap the empty draw pile to pass the flip.
