**`foreach` runs your code once for every player who is connected.** It also works for vehicles, actors and your own lists.

![A normal loop looks at every id, also the empty ones. foreach only visits the players who are there](https://raw.githubusercontent.com/wiki/itsneufox/pp_foreach/images/foreach.svg)

This one says hello to everybody:

```pawn
#include <pp_foreach>

foreach (new i : Player)
{
    SendClientMessage(i, -1, "Hello!");
}
```

`i` is the id of a player, and another one each time. You don't have to check `IsPlayerConnected`.

## Start here

1. [Installation](Installation)
2. [Your first loop](Your-first-loop)
3. [Built-in iterators](Built-in-iterators): what you can loop over

That's enough to begin. Read the other pages when you need them.

* Don't know a word? See [Words](Words)
* Something doesn't work? See [Troubleshooting](Troubleshooting)
* Want code to copy? See [Examples](Examples)
* You already use another `foreach`? See [Moving from foreach or y_iterate](Moving-from-foreach-or-y_iterate)

---

[<kbd>Installation →</kbd>](Installation)

> [!WARNING]
> An LLM helped write this wiki. A human corrected and reviewed it.
