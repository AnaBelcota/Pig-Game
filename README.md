# Udemy Mini-Project: Pig Game (Dice Game)

A classic two-player dice game built with **HTML**, **CSS**, and vanilla **JavaScript**.

## Game Rules & Gameplay

- **2-Player Mode:** Players take turns rolling a single die.
- **Roll Dice:**
  - Rolling **2 through 6** adds the rolled value to the player's **current score**.
  - Rolling a **1** resets the current score to **0** and immediately ends the turn, passing control to the other player.
- **Hold Score:** A player can choose to **Hold** at any point during their turn. This locks in their current round score, adds it to their **total score**, and ends their turn safely without risking a roll of 1.
- **Winning Condition:** The first player to reach **100 total points** wins the match.

## Features

- **Random Dice Generation:** Realistic pseudo-random dice rolls.
- **Dynamic Visuals:** Real-time updates for dice faces, active player highlights, and score displays.
- **Turn Switch Logic:** Automatic turn transition on rolling 1 or manual switch on Hold.
- **Reset Option:** Dedicated **New Game** button to reset state and scores without reloading the page.
