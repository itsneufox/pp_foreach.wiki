| Name | Contains |
|---|---|
| `Player` | Real players, without NPCs |
| `Bot` or `NPC` | NPCs |
| `Character` | Players and NPCs |
| `PlayerInVehicle[vehicleid]` | Players and NPCs in this vehicle. Needs v1.2.0 |
| `Vehicle` | Vehicles |
| `Actor` | Actors |

## Players in a vehicle

```pawn
stock MessageVehicle(vehicleid, const message[])
{
    foreach (new i : PlayerInVehicle[vehicleid])
    {
        SendClientMessage(i, -1, message);
    }
}
```

It is always right, also when you move or kick players inside the loop. If the vehicle is empty or doesn't exist, the loop doesn't run.

It only works in `foreach`, with a new variable: `new i`. `Reverse` and functions such as `Iter_Count` don't work with it.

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
