# Pokerio

In this doc we describe the rough plan we have for Pokerio.

### About

The aim of the project is to create a simple mobile application for playing poker. The application will be available for Android phones. The project is motivated by the lack of applications that allow you to play poker with a group of friends using virtual chips that are not tied to any physical currency. Users will connect to each other through a central server.

### Target group

We target adult groups of friends from all over the world, who are interested in playing poker. A single game can be played by 2-8 players.

### Features

- Create a new lobby
- Join a lobby
- Manage a lobby
- Gameplay (as in the "Texas Holdem" poker variant), one game consists of:
  - Each player receives two cards
  - The small blind and big blind players buy into to the game (big blind = 2 * small blind)
  - The following players have to either pass, match the highest bid or bet more (if they pass their bets are pulled away into the winnings pool)
  - The first round ends when all the players' bids match each other
  - Three cards are put face-up on the table
  - Players can pass, match or bet (as before)
  - The round ends as before
  - Two more rounds pursue - one card is added to the table each time
  - A winner is decided after the last round — the winner is the player with the highest hand (Royal Flush, Straight Flush, Four-of-a-kind, Full House, Flush, Straight, Three of a kind, Two pairs, Pair, high card), or the last player in the game. *Player hand - 5 out of 7 of the cards the player can see and may choose freely (5 on the table and 2 in the player's hand)*
  - The winner takes all the money from the winning pool - if there are multiple winner then the pool is split evenly

### Tech-stack

- Kotlin + Jetpack Compose
- Typescript + Node.js (express)
- Firebase Cloud Messaging
- PostgreSQL

### Tools

- Github (Github Actions, Issues, Pull Requests, Milestones)
- Oracle Cloud Infrastrutcture
- JUnit
- Jetpack Compose testing API
- Jest + Supertest