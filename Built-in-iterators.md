| Name | Contains |
|---|---|
| `Player` | Real players, without NPCs |
| `Bot` or `NPC` | NPCs |
| `Character` | Players and NPCs |
| `Vehicle` | Vehicles |
| `Actor` | Actors |

## When they change

* They are updated automatically, also for vehicles and actors that another script creates, and for the carriages of trains
* Players are added before your `OnPlayerConnect`, and removed after every `OnPlayerDisconnect`
* If a filterscript returns 0 in one of these callbacks, the server doesn't call it in the filterscripts loaded after it. Their iterators then miss that change

To leave some of them out, see [Options](Options).

## Connecting and disconnecting

In both callbacks the player is in the iterator:

```pawn
public OnPlayerDisconnect(playerid, reason)
{
    foreach (new i : Player)
    {
        if (i == playerid) continue; // Still in the iterator here
        SendClientMessage(i, -1, "Somebody left.");
    }
    return 1;
}
```

---

[<kbd>← Your first loop</kbd>](Your-first-loop) [<kbd>Loops →</kbd>](Loops)
