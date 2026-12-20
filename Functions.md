`Name` is an iterator, or one of an array, such as `Friends[playerid]`.

| Function | Result |
|---|---|
| `Iter_Add(Name, value)` | `true`, or `false` if it was there already or doesn't fit |
| `Iter_Remove(Name, value)` | `true`, or `false` if it wasn't there |
| `Iter_Contains(Name, value)` | `true` or `false` |
| `Iter_Count(Name)` | The number of values |
| `Iter_Clear(Name)` | Removes every value |
| `Iter_Free(Name)` | The lowest value that isn't in it |
| `Iter_Alloc(Name)` | The same, and adds it |
| `Iter_Random(Name)` | A random value |
| `Iter_First(Name)`, `Iter_Last(Name)` | The lowest and highest value |
| `Iter_Next(Name, value)`, `Iter_Prev(Name, value)` | The value after or before another one |

Functions that return a value return `ITER_NONE` (-1) when there is none.

Check for it when the iterator can be empty:

```pawn
new winner = Iter_Random(Player);
if (winner != ITER_NONE) SendClientMessage(winner, -1, "You won!");
```

---

[<kbd>← Your own iterators</kbd>](Your-own-iterators) [<kbd>PawnPlus containers →</kbd>](PawnPlus-containers)
