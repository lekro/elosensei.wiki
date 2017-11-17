# Recalling the top players

Use the `top` command.

USAGE: `top [number] [method]`

Gives a list of the `[number]` top players, using `[method]` of computing their score.

# Recalling players

Use the `player` command.

USAGE: `player PLAYER [page]`

## Recalling by discord user ID

Simply use the discord user ID as `PLAYER`. 

For example, `player 1234567890` recalls the player (if there is one) with discord user ID `1234567890`.

## Recalling by discord name

Use the beginning part of the discord nick or name as `PLAYER`.
All the players whose names start with `PLAYER` will show up. In case there are too many, it may
be required to include the optional `page` argument to show a different page of results.

## Recalling by mention

Mention someone as PLAYER. Do note that people get annoyed by mentions.

# Recalling events

Use the `show` command.

USAGE: `show ID_OR_DATE [page]`

## Recalling by event ID
Specifying an integer for `ID_OR_DATE` recalls the event with that eventID.

For example, `show 2` will show the event with event ID 2, if such an event exists.

## Recalling by date
Specifying a date in the format `YYYY-mm-dd` for `ID_OR_DATE` will recall all events which occurred on that day. This
may create more pages of events than can be displayed at once without getting ratelimited. In that case, the first 
event card will also have something about which page of cards is being shown. The optional argument `page` specifies which page is to be shown in that case.