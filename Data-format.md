### Event history
* `timestamp` - the timestamp of data entry or of the event
* `eventID` - provided for convenience in comparison
* `playerID` - the player's discord id
* `elo` - the player's elo rating at that time
* `new_elo` - the player's new elo rating after the event
* `team` - the player's team number. Doesn't matter for non-match events.
* `status` - win/loss/draw in case of matches. Otherwise, could be `delta` for a delta-adjustment, or `set` for an absolute adjustment.
* `value` - The K factor used in case of matches, or the delta or new Elo value.
* `comment` - A description, reason, or comment about the event.

### User status
* `name` - the discord name of the user
* `elo` - the elo rating of the user
* `wins` - number of wins
* `losses` - number of losses
* `matches_played` - number of total matches played (not all events)
* `rank` - the player's current rank
* `color` - the player's current color (determined by rank)