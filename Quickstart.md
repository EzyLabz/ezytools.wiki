# Quickstart

Build a `!roll` command that rolls a die with the number of sides the user chooses. If you haven’t set up EzyTools yet, see [Installation](Installation).

## Write the command

Add this handler to your Yapper bot and register it as `roll` using your bot’s existing command setup.

```python
from random import randint

from ezytools import Argument, ArgumentError, parse_arguments


def roll_command(msg):
    try:
        args = parse_arguments(msg, [
            Argument("sides", int, minimum=2, maximum=100),
        ])
    except ArgumentError as error:
        return msg.reply(f"{error}\nUsage: !roll <sides>")

    sides = args["sides"]
    result = randint(1, sides)
    return msg.reply(f"🎲 You rolled {result} on a {sides}-sided die.")
```

`Argument` defines what the command accepts. Here, `sides` is a required whole number between 2 and 100. `parse_arguments()` reads the command arguments and returns them by name. If the input is invalid, it raises `ArgumentError` so your handler can send a helpful reply.

## Try it in Yapper

| Type this | What happens |
|---|---|
| `!roll 6` | The bot replies with a random number from 1 to 6. |
| `!roll` | The bot says `sides` is missing and shows the usage. |
| `!roll banana` | The bot reports invalid input and shows the usage. |
| `!roll 101` | The bot says `sides` must be at most 100. |

Next, read [Command Arguments & Validation](Command-Arguments-and-Validation) to learn about optional arguments, default values, and fixed choices.