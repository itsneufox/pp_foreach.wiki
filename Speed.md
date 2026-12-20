Compared with the public versions of [samp-foreach](https://github.com/karimcambridge/samp-foreach), [Open-GTO foreach](https://github.com/Open-GTO/foreach) and [YSI](https://github.com/pawn-lang/YSI-Includes):

| Nanoseconds per operation | pp_foreach | samp-foreach | Open-GTO foreach | YSI y_iterate |
|---|---:|---:|---:|---:|
| Loop, 1000 of 1000 values | **13** | **12** | **12** | 17 |
| Loop, 50 of 1000 values | **14** | **15** | **15** | 17 |
| Loop over 50 connected NPCs (`Character`) | **14** | **15** | **16** | 17 |
| Loop with an existing variable, 1000 of 1000 values | **16** | **17** | 18 | 18 |
| Add and remove 1000 values, in order | **158** | 5,100 | 5,125 | 192 |
| Add and remove 1000 values, shuffled | **222** | 6,130 | 6,342 | 278 |
| `Iter_Contains` | **42** | **44** | 47 | 48 |
| `Iter_Random`, 50 of 1000 values | **179** | 581 | 577 | 456 |
| `Iter_Last`, 50 of 1000 values | **55** | 385 | 395 | 90 |
| `Iter_Free`, the first 500 of 1000 used | **2,500** | 10,500 | 10,750 | 11,500 |
| `Iter_Clear`, 1000 of 1000 values | **7,812** | 19,531 | 22,135 | 16,927 |
| Add 50 of 1000 values and `Iter_Clear` | **12,750** | 52,750 | 53,000 | 28,250 |

AMD Ryzen 7 5800X 8-Core Processor, Linux, 7 runs, median. Bold: the fastest, and anything within 10% of it.
Without a library, checking every id with `IsPlayerConnected`: 460 per connected NPC.

* **Loops are as fast** as in the standalone versions, and slightly faster than in YSI
* **Adding and removing is much faster** than in the standalone versions, and faster than in YSI
* `Iter_Random`, `Iter_Last`, `Iter_Free` and `Iter_Clear` are faster than in all of them. `Iter_Contains` is about the same
* This is for scripts compiled with `-d3`. With other options the differences can be smaller

Check it yourself. This downloads the other libraries at fixed commits, runs the same [script](https://github.com/itsneufox/pp_foreach/blob/main/tests/benchmark.pwn) with each of them, checks that they all get the same results, and prints the table above:

```bash
python3 tests/benchmark.py --server-root /path/to/openmp-server --include-dir /path/to/includes
```

YSI also needs [amx_assembly](https://github.com/Zeex/amx_assembly) in one of the include folders.

The numbers depend on your computer, so compare the columns instead of the exact times.

---

[<kbd>← Options</kbd>](Options)
