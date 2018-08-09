
# Calm Down and Gamble!

Because who really pays attention during trash anyways?

Calm Down and Gamble is an addon that makes use of the `/roll` command in WoW so that you can gamble on the outcome of rolls, like playing dice! There are a number of game modes from High-Low (Lowest roll pays difference to Highest roll) to Yahtzee! The easy to use UI makes rolling, keeping track of rolls, and paying your friends when you lose, fun and easy!

## The UI

Calm Down and Gambling has 2 main UI configurations, "Casino Mode" and "Player Mode". You can toggle between the two UIs by right clicking on  the frame, or using the mini-map button. To show the UIs when hidden, you can use the mini-map button or `/cdg` 

### Player Mode
[[images/CDG_Small.PNG]]

The Player UI will automatically pop up if another player starts a game with the Casino UI in your group. In player mode, you have 3 buttons:

- Enter: Enters 1 in the chat box to register for the next round
- Roll!: Performs the `/roll` for the correct range for the given game mode. 
- Payout: Opens trade and enters the correct gold amount. *IMPORTANT This will never press the trade button or commit to a trade for you. The API is properly locked by Blizzard*

### Casino Mode

[[images/CDG_Main.PNG]]

In Casino mode, the you can host new games for your friends! You'll notice you have the same Player UI at the top, but below you have:

- Bet Amount Box: Sets the Gold amount for the next game (defaults to 100) 
- NewGame | LastCall | StartRolls | Status:  This box toggles between the game modes, press `NewGame` to start a game, `LastCall` to start a 10 second timer before Rolls begin, `StartRolls` ends the timer immediately and starts, and `Status` prints in Chat who has not yet rolled. 
- HiLo | LilOnes | < Game Mode >: This is another rotating toggle button, one for each game mode. Set this before pressing NewGame
- Party | Raid | Say | Guild | CDG: Select the Chat Channel, CDG is a custom channel you can create with slash commands. 
- Reset: Ends the current game and resets

### Score Board 

[[images/CDG_Scores.PNG]]

There's now a scoreboard so you can watch your friends roll! Ranks from winner to loser top-down. 

## GameModes

#### High-Low
Game Mode where the highest roller gets paid by the lowest roller the
difference in their rolls.

#### Inverse
The flip of high-low the lowest roller gets paid the difference by the highest.

#### Big TWOS
Big Twos is like High-Low but the only rolls go 1-2. If you like tiebreakers
and suspense, this game is for you. The gold amount in the box corresponds to
the bet for the game. 

#### Yahtzee
Based on the classic game Yahtzee this game mode has players roll 5 digit
numbers, in attempt to score Yahtzee!




## *New* Calm Down and Gamble CLIENT
New with the latest release we've added a client window! If someone in your
guild or group is running a Calm Down and Gamble Casino and you have this addon
installed when they start a game you will be presented with a pop up that helps
you gamble!

### Slash Commands
*/cdg* - Shows the calm down and gamble client. Not necessary as it shows
up when a new game is started, but if you want to bring it up ahead of time you
can

*/cdgchide* - Hides the client

*/cdgcdisable* - Disables the auto-opening of the client GUI when a new game
starts

*/cdgcenable* - Enables the auto-opening of the client GUI when a new game
starts

### Buttons 
*Roll* - Rolls the correct range based on the current game settings

*Enter* - Enters the current game 

*Payout* - Automatically trade the winner! First button press opens the trade
window, second button press adds the money. Just spam the button when you lose
until the winner accepts the trade. 



## Source Code!!
https://github.com/manistal/calmdownandgamble

## Special Thanks
Phones - Developer
Spikedude - Beta Tester

[Calm Down] US-Magtheridon - Gambling guild with a raiding problem. 


