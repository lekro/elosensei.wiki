The bot will save periodically, upon request, and on shutdown, depending on the configuration.

# Forcing the bot to save dataframes

Use the `save` command. No arguments are needed.

USAGE: `save`

# Getting backups of the dataframes from the bot

You can request a backup of a dataframe from the bot with the `backup` command.

USAGE: `backup <name>`

This will have the bot upload a pickle of the requested dataframe. You can then download it and manipulate it:

```
import pandas as pd

df = pd.read_pickle('/path/to/your/pickle')
# Perform operations on df
```