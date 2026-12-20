Replace the include with `#include <pp_foreach>`, and don't include both. Most scripts don't need other changes.

* `Iter_Init` is not needed anymore. It still works, and empties an array of iterators
* `Iter_SafeRemove` is not needed anymore, but still works. You can use `Iter_Remove` inside a loop

## What is missing

* The streaming iterators, such as `PlayerPlayersStream`
* YSI's special iterators and `iterfunc`

---

[<kbd>← Examples</kbd>](Examples) [<kbd>Troubleshooting →</kbd>](Troubleshooting)
