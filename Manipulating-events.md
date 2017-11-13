Using the new API, it is easy and intuitive to add, edit, and delete events in the event history. Events are assigned an event ID which you can use to refer to a particular event. However, timestamps are the way events are ordered.

# Adding events
`elo add EVENT`

# Editing events
`elo edit EVENTID NEWEVENT`

Note that editing an event causes the bot to recalculate Elo ratings for everyone from scratch!

# Deleting events
`elo delete EVENTID`

Note that deleting an event causes the bot to recalculate Elo ratings for everyone from scratch!

# Specifying events (as in NEWEVENT or EVENT)

`EVENT := EVENTTYPE EVENTSPEC`
EVENTTYPE determines the parsing of EVENTSPEC.