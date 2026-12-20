An iterator is a list of unique numbers, from 0 to its size - 1. Use one when you would otherwise loop over every player to find a few:

```pawn
new Iterator:Admins<MAX_PLAYERS>;

stock MakeAdmin(playerid)
{
    Iter_Add(Admins, playerid);
}

stock MessageAdmins(const message[])
{
    foreach (new i : Admins) SendClientMessage(i, -1, message);
}

public OnPlayerDisconnect(playerid, reason)
{
    Iter_Remove(Admins, playerid);
    return 1;
}
```

Your own iterators are not updated automatically, so remove players when they leave.

Iterators don't have to be initialised. Names can have up to 26 characters.

## Arrays of iterators

```pawn
new Iterator:Friends[MAX_PLAYERS]<MAX_PLAYERS>;

stock AddFriend(playerid, friendid)
{
    Iter_Add(Friends[playerid], friendid);
    foreach (new i : Friends[playerid]) printf("%d", i);
}
```

Don't use an index with side effects, such as `Friends[i++]`: it can run more than once.

## Finding a free slot

`Iter_Alloc` adds the lowest value that isn't used yet, and returns it:

```pawn
#define MAX_HOUSES 100
new Iterator:House<MAX_HOUSES>;

stock CreateHouse()
{
    new id = Iter_Alloc(House);
    if (id == ITER_NONE) print("There are no free houses left");
    return id;
}
```

All functions are in [Functions](Functions).

---

[<kbd>← Loops</kbd>](Loops) [<kbd>Functions →</kbd>](Functions)
