The following diagram shows a general overview of how the architecture of the Pokerio project is built:

![image](https://user-images.githubusercontent.com/10947344/235369927-e0d45117-dc9d-49d5-bc9c-d52df23691f7.png)

The system consists of two main components:
- the Pokerio app
- the Pokerio server

### The Pokerio app

The Pokerio app is the component that the user interacts with. It is responsible for keeping track of the game's state and notifying the server about the user's actions and receives information about other users' actions through Firebase Cloud Messaging.

The app is built with Kotlin and Jetpack Compose, which are the leading technologies used by modern Android apps. They allow for faster development, easier testing and better backwards-compatibility compared to Java and traditional XML layouts which are the main motivating factors behind this choice.

### The Pokerio server

The Pokerio server is the component that handles most of the games logic and verifies all player actions.

#### PostgreSQL Database

The Pokerio server holds player info and game states in a PostgreSQL database, where they are kept only as long as necessary - users are deleted after leaving their game and games are deleted after the last user leaves the game. This approach allows us to keep the database size as small as possible, which will increase performance and maintenance costs in the future. It also allows for easier scaling when the number of users grows, but not the number of concurrent games.

We've chosen PostgreSQL, because of its open-source nature, wide and active community and good support for Node.js.

#### Node.js API

The API is built using Node.js and express in TypeScript. The Pokerio app can notify the server about the user's actions by making requests to the API. Later, the server will use Firebase Cloud Messaging to send the response to all the players in the game if the game state changes. Sometimes the API will also respond with a standard HTTP response if a large message needs to be sent only to a particular player and not the entire lobby (ex. the list of all players to a player who joins the lobby, while the rest only receives a message about the single player joining).

We've chosen this method of communication as it doesn't require keeping a persistent open connection to each user and optimizes battery usage on Android devices, as there is only one global Firebase Messaging Service running on each device, which is used by different apps. It also makes it easy to reach all the players inside a lobby and delivers messages quickly.