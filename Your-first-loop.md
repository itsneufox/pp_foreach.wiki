Do this after the [installation](Installation). It takes about 5 minutes.

## 1. Say something to everybody

Make a new gamemode with this:

```pawn
#include <open.mp>
#include <pp_foreach>

main() {}

public OnPlayerConnect(playerid)
{
    foreach (new i : Player)
    {
        SendClientMessage(i, -1, "Somebody joined!");
    }
    return 1;
}
```

Compile it, start the server and join. You see this in the chat:

```
Somebody joined!
```

If a friend joins now, both of you see it. The line in the loop runs once for every player, and `i` is the id of that player.

## 2. Leave somebody out

`continue` goes to the next player. With this, the player who joins doesn't get the message, but everybody else does:

```pawn
foreach (new i : Player)
{
    if (i == playerid) continue;
    SendClientMessage(i, -1, "Somebody joined!");
}
```

## 3. Make your own list

`Player` is a list that is made for you. You can also make one, for example for the players in a race. Put this in your gamemode:

```pawn
new Iterator:Race<MAX_PLAYERS>;

public OnPlayerCommandText(playerid, cmdtext[])
{
    if (!strcmp(cmdtext, "/race"))
    {
        Iter_Add(Race, playerid);
        foreach (new i : Race) SendClientMessage(i, -1, "Somebody joined the race!");
        return 1;
    }
    return 0;
}

public OnPlayerDisconnect(playerid, reason)
{
    Iter_Remove(Race, playerid);
    return 1;
}
```

Type `/race`. Only the players in the race see the message.

**Always remove players from your own lists when they leave.** Only the built-in ones, such as `Player`, do that by themselves.

## Remember

1. `foreach (new i : Player)` visits every connected player
2. `Iter_Add` and `Iter_Remove` change your own lists
3. Remove players from your own lists in `OnPlayerDisconnect`

---

[<kbd>← Installation</kbd>](Installation) [<kbd>Built-in iterators →</kbd>](Built-in-iterators)
