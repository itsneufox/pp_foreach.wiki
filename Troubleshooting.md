Search this page for the message you see (`Ctrl+F`).

## The compiler gives an error

| Message | How to fix it |
|---|---|
| `cannot read from file: "pp_foreach"` | `pp_foreach.inc` isn't in your include folder. See [Installation](Installation) |
| `cannot read from file: "PawnPlus"` | You also need `PawnPlus.inc` from [PawnPlus](https://github.com/IS4Code/PawnPlus/releases/latest) |
| `undefined symbol "foreach"` | `#include <pp_foreach>` is missing at the top of your script |
| `undefined symbol "pp_h@Admins"` | There is no iterator called `Admins`. Check the spelling, or make it: `new Iterator:Admins<MAX_PLAYERS>;` |
| `undefined symbol "pp_c@Admins"` | The same, or the size is missing: `new Iterator:Admins;` has no `<MAX_PLAYERS>` |
| `pp_foreach replaces foreach and y_iterate` | Another `foreach` or y_iterate is included as well. Use only one |
| `invalid expression, assumed zero` on the line of a loop | There may be a tab after `new`. Use a space |

On Linux, compile with `-Z+`.

## The log says `Function not registered`

The PawnPlus plugin isn't loaded. See [Installation](Installation).

## A loop doesn't compile

* The compiler is older than 3.10.11
* The name of the iterator has more than 26 characters
* A [container loop](PawnPlus-containers#limits) is used with an existing variable or `Reverse`

## A loop never ends

The loop variable was set to a value that isn't in the iterator.

## A loop over a list ends early

The list was changed inside the loop. Use [`iter_erase`](PawnPlus-containers#removing-elements).

## A player is missing, or still there after leaving

A filterscript returns 0 in `OnPlayerConnect` or `OnPlayerDisconnect`. The server then doesn't call it in the filterscripts loaded after it. Return 1 there.

---

[<kbd>← Moving from foreach or y_iterate</kbd>](Moving-from-foreach-or-y_iterate) [<kbd>Words →</kbd>](Words)
