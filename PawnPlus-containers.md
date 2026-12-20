```pawn
foreach (new value : List(list))              // Every value of a list
foreach (new key : Map(map))                  // Every key of a map
foreach (new value : Pool(pool))              // Every value of a pool
foreach (new Float:x : List(list))            // With a tag
foreach (new data[E_DATA] : List(list))       // Whole arrays, with `enum _:E_DATA`
```

`foreach_iter` gives you the PawnPlus iterator of a loop, for everything else:

```pawn
foreach (new key : Map(map))
{
    printf("%d = %d", key, iter_get(foreach_iter(key)));
}

foreach (new value : List(list))
{
    if (value == 5) iter_erase(foreach_iter(value), true);
}
```

| Loop | The variable is | `iter_get(foreach_iter(...))` is |
|---|---|---|
| `List(list)` | The value | The value |
| `Map(map)` | The key | The value of that key |
| `Pool(pool)` | The value | The value |

## Removing elements

Only remove elements with `iter_erase(foreach_iter(name), true)`. If the container is changed in another way, such as with `list_remove`, the loop can end early.

## Arrays

Declare the enum with `_:`. Without it the compiler gives tag warnings, as it does for PawnPlus's own functions:

```pawn
enum _:E_REPORT { ReportPlayer, Float:ReportX, ReportText[64] }
```

Cells that an element doesn't fill are 0. If the array is too small, the rest of the element is left out.

## Limits

* Don't use `wait_ms` and similar functions inside these loops, because PawnPlus deletes the iterator in the meantime
* An empty element (an array with 0 cells) causes an error when you loop with a single value
* They need a new variable: `foreach (new value : List(list))`
* They don't work with `Reverse` or linked lists

---

[<kbd>← Functions</kbd>](Functions) [<kbd>Examples →</kbd>](Examples)
