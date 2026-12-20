**Not sure? Use the first one.**

```pawn
foreach (new i : Player)            // The usual way
foreach (new Group:group : Groups)  // With a tag
foreach (i : Player)                // With an existing variable
foreach (new i : Reverse(Player))   // From high to low
foreach (new i : Friends[playerid]) // One iterator of an array
foreach (Player, i)                 // The oldest syntax also works
```

Values are visited in ascending order, or descending with `Reverse`. `break`, `continue` and `return` work as in other loops.

## Changing the iterator inside a loop

You can add and remove values while looping, including the current one:

```pawn
foreach (new i : Vehicle)
{
    DestroyVehicle(i);
}
```

* A value that is removed before the loop gets there is not visited
* A value that is added further ahead is visited
* `Iter_Clear` ends the loop, even if you add values after it

## The loop variable

Don't set it to a value that isn't in the iterator. The loop may then never end.

After a loop with an existing variable, that variable is -1, unless you left the loop with `break`.

---

[<kbd>← Built-in iterators</kbd>](Built-in-iterators) [<kbd>Your own iterators →</kbd>](Your-own-iterators)
