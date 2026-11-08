# Command Arguments & Validation

Use `Argument` and `parse_arguments()` to describe what a Yapper command accepts. EzyTools converts the input to the types you specify and returns a dictionary keyed by argument name. If the user enters invalid input, it raises `ArgumentError` so your command can explain what went wrong.

For a complete first command, see the [Quickstart](Quickstart).

## Required and optional arguments

This `!roll` command takes a required number of sides and an optional number of dice. If the user leaves out the count, it rolls one die.

```python
from random import randint

from ezytools import Argument, ArgumentError, parse_arguments


def roll_command(msg):
    try:
        args = parse_arguments(msg, [
            Argument("sides", int, minimum=2, maximum=100),
            Argument("count", int, optional=True, default=1, minimum=1, maximum=10),
        ])
    except ArgumentError as error:
        return msg.reply(f"{error}\nUsage: !roll <sides> [count]")

    rolls = [randint(1, args["sides"]) for _ in range(args["count"])]
    return msg.reply("🎲 " + ", ".join(map(str, rolls)))
```

| Input | What happens |
|---|---|
| `!roll 6` | Rolls one six-sided die. |
| `!roll 6 3` | Rolls three six-sided dice. |
| `!roll` | Reports that `sides` is missing. |
| `!roll banana` | Reports that `sides` must be an integer. |
| `!roll 6 11` | Reports that `count` must be at most 10. |

Arguments are read in order. Put required arguments before optional ones and supply defaults in the right type, such as `default=1` for an `int`.

## Supported types

| Type | Example input | Parsed value |
|---|---|---|
| `str` | `"hello world"` | `"hello world"` |
| `int` | `42` | `42` |
| `float` | `2.5` | `2.5` |
| `bool` | `yes` | `True` |
| `"user"` | `<@user-id>` | `"user-id"` |
| `"channel"` | `<#channel-id>` | `"channel-id"` |
| `"duration"` | `10m` | `600` seconds |

The user and channel types extract IDs. Use your bot’s SDK if you need to look up the actual user or channel.

## Restrict an argument to fixed choices

Use `choices` when a command accepts a specific set of values:

```python
args = parse_arguments("public", [
    Argument("visibility", choices=("public", "private")),
])
# {"visibility": "public"}
```

## Capture the rest of a message

Set `rest=True` on the final string argument to capture multiple words without requiring quotes. This works well for moderation reasons or announcement text.

```python
args = parse_arguments("<@user-id> Repeated spam in general", [
    Argument("target", "user"),
    Argument("reason", rest=True),
])
# {"target": "user-id", "reason": "Repeated spam in general"}
```

## Handle invalid input

Catch `ArgumentError` around the parsing step. Reply with the error and an example or usage line, then stop the handler before it performs the command’s action. EzyTools raises this error for missing required arguments, invalid values, broken quotes, and extra arguments.

You can also pass just the argument text, such as `"6 3"`, to `parse_arguments()` when trying an example outside your bot.