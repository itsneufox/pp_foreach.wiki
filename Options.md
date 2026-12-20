You don't need this page to use pp_foreach. These are extras.

Define these before including pp_foreach to leave out [built-in iterators](Built-in-iterators):

| Define | Leaves out |
|---|---|
| `PP_FOREACH_NO_PLAYERS` | `Player`, `Bot`, `NPC`, `Character` and `PlayerInVehicle` |
| `PP_FOREACH_NO_VEHICLES` | `Vehicle` |
| `PP_FOREACH_NO_ACTORS` | `Actor` |

```pawn
#define PP_FOREACH_NO_ACTORS
#include <pp_foreach>
```

---

[<kbd>← Words</kbd>](Words) [<kbd>Speed →</kbd>](Speed)
