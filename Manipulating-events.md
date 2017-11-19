Using the new API, it is easy and intuitive to add, edit, and delete events in the event history. Events are assigned an event ID which you can use to refer to a particular event. However, timestamps are the way events are ordered.

# Adding events

Use the `add` command.

USAGE: `add EVENTTYPE EVENTSPEC`

where `EVENTTYPE` is a valid event type and `EVENTSPEC` is the specification for the event

## Adding a match

`EVENTSPEC` will be of the format
`TEAM1 TEAM1-STATUS TEAM2 TEAM2-STATUS [-k kFactor] [-t YYYY-mm-dd/HH:MM] [-c "comment"]`.

### Defining teams
Teams are formatted as players separated by spaces. You can use mentions, player names,
or discord's userIDs. If you wish to use player names which have spaces in them, enclose
the entire player name in quotes.

Team statuses are defined in the configuration. Try win, loss, or draw.
Note that if a player has the same name as a team status, you cannot use their player name
to add them to a team.

For example, `add match player1 win player2 loss` adds a match where player1 won against player2.

### Custom K factor
If you wish to change the match weighting, use a custom K factor.
After all the teams, specify the K factor as an integer after the -k flag.

For example, `add match player1 win player2 loss -k 35` adds a match where player1 won against player2, with a K factor of 35.

## Adding an adjustment event
`EVENTSPEC` will be of the format
`PLAYER VALUE [-t YYYY-mm-dd/HH:MM] [-c "comment"]`

Just like in matches, `PLAYER` can be a mention, player name, or discord user ID.
Valid adjustment event types include `set`, `delta`, and `delta_inline`.

### Set events:
"Set events" set the player's Elo rating to the value specified by `VALUE`.

This is useful to specify a player's initial score if all or part of the match
history has been lost. Be sure to specify the timestamp if other matches are to
be recorded in the past.

For example, `add set player1 1240` sets player1's Elo rating to 1240.

(Even though maybe it's a bit confusing to say `add set`, the way it works is
that the bot adds an event of type `set`, with a particular timestamp. This 
way of thinking is important when considering that the bot can recalculate
the Elo ratings and scores of all players on the fly.)

### Mask events
"Mask events" add a mask on top of the player's Elo rating, boosting or punishing 
their score as it appears in the `top` or `player` commands. This is useful
if you wish to reward/punish players with some change in score, without breaking
the dynamics of Elo rating.

To specify an Elo mask, use `mask PLAYERNAME MASK`. You can have a negative `MASK`.
The `PLAYERNAME` is parsed as it is in matches.

### Delta events
"Delta events" are delta events, except they change the player's actual
Elo rating instead of changing a mask. This is useful for documenting achievements
and other things which reflect a player's skill. However, do note that the following
situation is possible:
- Player 1 has 1200 elo
- Player 2 has 1200 elo
- Player 1 is punished with -200 elo
- Player 1 wins against player 2.
- Result is that player 2 loses more elo than expected through a loss because player
1's skill is actually that of a 1200 elo player, but the system thought he was 1000 elo.

However, since achievements are ideally not completely arbitrary, they could actually 
reflect an increase in a player's skill level.

To specify an Elo delta, use `delta PLAYERNAME DELTA`. You can have a negative `DELTA`.
The `PLAYERNAME` is parsed as it is in matches.

## Common options
These options can be set for all events.

### Custom timestamp
If you wish to record matches which occurred in the past, specify a custom timestamp.
After all the teams, specify the timestamp in the format YYYY-mm-dd/HH:MM after the 
-t flag. The time must be in 24-hour format and in the UTC timezone.

For example, `add match player1 win player2 loss -t 1999-12-31/23:59` records a match where player1 won against player2 on Dec. 31, 1999, one minute before midnight in UTC.

### Comment
A comment can be specified by entering text inside quotes after a -c. This appears
when showing matches and is useful to document the occasion or reason for an event.

For example, `add delta player1 160 -c "Achievement get~!"` will add 160 points to player1's masked score, and assign the comment `Achievement get~!` to the event.

# Editing events

Use the `edit` command.

USAGE: `elo edit EVENTID EVENTTYPE EVENTSPEC`

`edit` replaces the event with the given `EVENTID` with the event specified by `EVENTTYPE EVENTSPEC`. The format of `EVENTTYPE EVENTSPEC` is the same as in the `add` command. The only difference is that any missing values will be filled in from the event which is being edited.

All the `edit` command does in the end is replace the old event with the new one.

*Note that editing an event causes the bot to recalculate Elo ratings for everyone from scratch!*

# Deleting events

Use the `delete` command.

USAGE: `delete EVENTID`

Deletes the event with event ID specified by `EVENTID`.

*Note that deleting an event causes the bot to recalculate Elo ratings for everyone from scratch!*

# Recalculating ratings

If you feel like the ratings/ranks/roles aren't correct, or you made some changes to the configuration, it may
be needed to recalculate the Elo ratings from scratch. Since the bot saves the entire event history,
this is no problem. Simply use the recalculate command.

USAGE: `recalculate`