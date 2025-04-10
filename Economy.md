Economy system can be toggled in the plugin config. This allows each player to have their own balance with wish they can do trades, pay each others, buy/sell items ect.

<br>

## Economy Features
- Custom money color and symbol.
- Debt system - Players can have negative balance.
- Tax system - Logs all revenue and transaction to later calculate due taxes.
- Log system - Keeps track of all transactions in log files.
- Item values - Give different items different values.

<br>

## Economy Commands
- `/economy [set/reset/give/take] <player> <amount>` : For admins to manage a player's balance.
- `/balance <player>` : Check your own or other player's balance.
- `/pay <player> <amount>` : Send money to other players.
- `/rollmoney ...` : For admins to roll random amount of money to all players.
- `/tax [calculate/collect]` : For admins to start tax collection.
- `/taxpay <amout>` : Pay due taxes, when taxes are being collected.
- `/balancefile <player>` : Display the YML balance file of a player (debug).
- `/balancetop [all/10/50/...]` : Display the players with the most money.
- `/spawntraderentity` : Spawns a villager players can use to sell economy items.

<br>

## Tax Records Book

This book is given to all players when the `/tax collect` command is ran.
Players can read the info in this book to know how much tax they are due.

<div align="left">
  <img src="https://github.com/user-attachments/assets/9eb48a9c-ce8a-4b19-b2ba-472c1820c150" width="250"/>
  <img src="https://github.com/user-attachments/assets/1ea15830-c0d8-47b8-a9da-0971b7bd00bd" width="250"/>
  <img src="https://github.com/user-attachments/assets/25dfe81a-ad2b-434b-9660-ba1de5d96489" width="250"/>
</div>

<br>

## Tax Logging

Taxes payouts will be automatically logged to the economy log files but also can be logged in a Discord channel using Webhook.

![image](https://github.com/user-attachments/assets/3736680f-7cce-4859-8576-63af53cfb2d3)
