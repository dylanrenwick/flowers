# Flowers
Flowers is a multiplayer, versus card game in which players are trying to build a bouquet of flowers in order to score points.  
All players play from a single shared deck (face down), and a single shared discard pile (face up).

The game operates on a turn cycle, with each player taking their turn in sequence.  
On a player's turn, they can play a card from their hand, or they can reveal and play a card from the top of the deck.

> [!NOTE]
> I'm not currently sure when the game ends.  
> A player completing their bouquet was my initial thought, but this encourages speed over strategy; if the game ends as soon as *a* player has 5 flowers, they have at least 1 more flower than all other players and are likely the winner.  
> The deck being empty is a more reasonable end condition, but makes total deck composition and size very important to balance and game length.

# Cards
Cards come in two main forms: **Flowers** and **Actions**.

## Flowers
**Flowers** are how players score points. When a player plays a **Flower**, they may choose to add it to their **Bouquet**. If they do not, it is discarded. 
A **Bouquet** is a row of up to 5 flowers arranged face up in front of the player. At the end of the game, each player scores their **Bouquet** and the highest score wins.

Different **Flowers** score differently. Some examples of what **Flower** cards might look like:
<p>
    <img width="200" src="img/card_flower_rose.png" hspace="10">
    <img width="200" src="img/card_flower_daisy.png" hspace="10">
    <img width="200" src="img/card_flower_orchid.png" hspace="10">
</p>

> [!NOTE]
> Score numbers are for demonstrative purposes only, balance comes later.

## Actions
**Actions** do things. They allow players to manipulate the game state and exert strategy beyond simply selecting their flowers.

Many **Actions** will involve manipulating the deck in some way. As the deck is shared between players, this provides an avenue for strategically manipulating what cards are provided to other players, or yourself.

Some examples of what **Action** cards might look like:
<p>
    <img width="200" src="img/card_action_clippetals.png" hspace="10">
    <img width="200" src="img/card_action_forage.png" hspace="10">
    <img width="200" src="img/card_action_compost.png" hspace="10">
</p>

> [!NOTE]
> - Clip Petals allows you to adjust your own strategy and mitigates getting disadvantaged by early decisions.  
>   Because actions *must* be played when revealed from the deck, Clip Petals could be disasterous for a player who already has a strong bouquet.
> - Forage can be used to try and get flowers you want, but can also be used to deny cards; remember when you play a flower you choose to add it to your bouquet or discard it.
> - Compost enables mind games and politicking. 

### Retain
Under normal play, when a player reveals a card from the top of the deck on their turn, the card is played immediately; If it is an **Action** it takes effect immediately, and if it is a **Flower** the player must either add it to their **Bouquet** or discard it immediately.  
Some actions include the **Retain** keyword. When revealed, these cards can instead be added to the player's hand. On a future turn, the player can choose to play a card from their hand instead of taking from the deck.

Some examples of what **Retain** cards might look like:
<p>
    <img width="200" src="img/card_retain_revive.png" hspace="10">
    <img width="200" src="img/card_retain_rethink.png" hspace="10">
    <img width="200" src="img/card_retain_goodharvest.png" hspace="10">
</p>

> [!NOTE]
> Retain actions should offer some reason to not always want to play them immediately.
> - Revive allows you to wait until a flower you want is in the discard pile
> - Rethink allows you to adjust your strategy, but only once your endgame is reached
> - Sabotage allows you to attack another player, but lets them choose the damage, and cannot be used if you've already solidified your position.

