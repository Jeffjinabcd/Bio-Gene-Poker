# Off by Default: rules

## The idea

Each player is one gene in the same liver cell, and everyone draws from the same deck. The deck stands for one genome and one nucleus that all genes share. To be expressed, a gene must pass every layer of control at once: open chromatin, the basal machinery at the promoter, the right combination of activators at the enhancer, no silencing, and the right signal at the right moment. More than half of all moments have no signal. When a gene finally fires, its activators fall off and it goes back to off.

## The deck

Suits are signal pathways, and each player's gene belongs to one suit. Ranks are parts of the regulatory machinery. Only the activators (2–8) depend on suit. Every other part is shared by all genes.

| Suit | Gene (liver cell) | Signal that turns it on |
|---|---|---|
| ♦ Diamonds | Sugar-making gene | Glucagon (fasting) |
| ♥ Hearts | Sugar-storing gene | Insulin (after a meal) |
| ♣ Clubs | Drug-cleanup gene | A drug or toxin |
| ♠ Spades | Infection-response gene | An infection signal |

| Rank | Part | What it does in the game |
|---|---|---|
| Q | HAT (histone acetylation) | Opens chromatin. It has to go on the gene first. |
| 10 | General transcription factors (TFIID on the TATA box) | Half of the basal pair at the promoter |
| A | RNA polymerase II | The other half of the basal pair |
| 2–5 | Activator A, own suit only | Binds the gene's enhancer |
| 6–8 | Activator B, own suit only | Binds the enhancer next to Activator A |
| K | Mediator | Loops the enhancer to the promoter. Optional, worth +1 mRNA. |
| J | HDAC or repressor | Attack: close a gene's chromatin, or knock off an activator |
| 9 | Insulator | Defense: blocks the next attack on your gene |
| Joker | DNA methylation | Locks a gene until it is demethylated |

Activators of other suits do nothing for you. Discard them, and someone else may pick them up.

## Building a gene

A gene is ready when its board holds:

1. **Chromatin: Q.** Goes first. Nothing else can be placed until a Q is down.
2. **Promoter: 10 and A.** The basal pair every gene needs.
3. **Enhancer: one Activator A (2–5) and one Activator B (6–8), both of your suit.** One activator alone is not enough.
4. **Optional: K (Mediator).** The gene makes 2 mRNA instead of 1.

A ready gene is still off. It turns on only when a signal card for its own pathway is flipped, and only if it is not methylated.

## A turn

Setup: each player picks a suit. Shuffle all 54 cards and deal 5 to each player. Put the rest face down as the draw pile and turn one card up to start the discard pile.

On your turn:

1. **Draw** one card: from the draw pile, the top of the discard, or the last signal card.
2. **Play** up to two cards: place a card on your gene, attack another gene, or set an insulator.
3. **Discard** down to 5 cards.
4. **Flip the signal:** turn over the top card of the draw pile. Each flip is one moment in the life of the cell.

| Signal card | Meaning | How often |
|---|---|---|
| 2–8 or a joker | Quiet. Every gene stays off. | 30 of 54 cards (56%) |
| 9, 10, J, Q, K or A | Signal for that suit | 6 of 54 per suit (11%) |

When a signal comes, every ready, unmethylated gene of that suit is transcribed at once, no matter whose turn it is. The player takes 1 mRNA, or 2 with a Mediator. The two activators then fall off into the discard pile. Chromatin and the basal pair stay. The signal card stays face up on its own spot beside the draw pile, so the next player may draw from the pile, take the top discard, or take the signal card. At the next flip an untaken signal card slides under the discard pile. If the draw pile runs out, shuffle the discard pile into a new one.

## Attacks, defense and silencing

Each of these counts as one of your two plays, except demethylation, which uses both.

| Card | Play it on | Effect | Biology |
|---|---|---|---|
| J as HDAC | Another gene | Discard that gene's Q. Its other cards stay but don't count, and nothing new can be added until a new Q goes down. | Deacetylation closes chromatin. |
| J as repressor | Another gene | Discard one of its activators. | A repressor pushes out activation. |
| 9 Insulator | Your own gene, one at a time | Blocks the next J or joker played on your gene. Both cards are then discarded. | An insulator keeps outside regulation off this gene. |
| Joker | Another gene | Methylates it. It can't be transcribed, and nothing new can be added. | DNA methylation silences a gene. |
| Discard 2 cards from your hand | Your methylated gene | Removes the joker. Uses both plays. | Silencing is easy to add and slow to undo. |

## Winning

The first gene to make 3 mRNA wins. At the end, count the signal flips and how many times each gene was on. Each gene is usually on in only a few percent of moments, and that number is the point of the game.
