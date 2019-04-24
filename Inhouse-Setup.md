**Add Steam account credentials.** The bot will use these credentials to log in to Dota and host lobbies.

_Steam profile ID: 76561197960287930, account name: GabeN, display name: Rabscuttle, password: 123passwordtest_

> Owner: !bot-add 76561197960287930 GabeN Rabscuttle 123passwordtest
>
>   Bot: Bot 76561197960287930 connected.
<br>Bot: 2 tickets loaded.
<br>Bot: Bot 76561197960287930 disconnected.
<br>Bot: Bot 76561197960287930 added.

> Owner: !bot-list
>
>   Bot: Bots
<br>     76561197960287930
<br>    Account Name: GabeN
<br>    Display Name: Rabscuttle
<br>    Status: BOT_OFFLINE
<br>    Tickets: 1111 - MyLeagueTicket, 7777 - MyLeagueTicket2

_The following commands must be sent from a Discord server and not a direct message._

**Create an inhouse league in a Discord server.**

> Owner: !league-create
>
>   Bot: Inhouse league created.

**Associate in-game league tickets with an inhouse.** Associating a ticket with an inhouse league adds the ticket to the pool of tickets available for the league to use.

_Dota league ID:  1111 Dota league name: MyLeagueTicket_

> Owner: !ticket-add 1111 MyLeagueTicket
>
>  Bot: Added ticket MyLeagueTicket to league.

**Set the inhouse league to use a ticket.** This will be the ticket the bot uses when hosting a lobby.

> Owner: !ticket-add 1111
>
>  Bot: League set to use ticket 1111 - MyLeagueTicket.