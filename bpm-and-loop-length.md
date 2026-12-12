# How tempo changes the length of a one-bar loop

A bar is a count, not a duration. At a faster tempo the same four beats pass in less time, so a one-bar loop gets shorter as the BPM goes up. If you are pasting loops next to each other in an editor, this is the number that decides whether they line up.

## The arithmetic

In 4/4 time one bar is four beats, and one beat is `60 / BPM` seconds. So:

```
bar length in seconds = 240 / BPM
```

| Tempo | One bar (4/4) | Four bars |
| --- | --- | --- |
| 80 BPM | 3.00 s | 12.00 s |
| 90 BPM | 2.67 s | 10.67 s |
| 100 BPM | 2.40 s | 9.60 s |
| 120 BPM | 2.00 s | 8.00 s |
| 140 BPM | 1.71 s | 6.86 s |
| 160 BPM | 1.50 s | 6.00 s |

## Why the number matters when you paste

Drag a one-bar WAV into an editor at the project's original tempo and it fits. Change the project tempo after that and the loop either has to be time-stretched or it stops sitting on the grid. The cleanest habit is to decide the tempo before exporting, then set the editor to the same value and leave both alone.

## Half-time and double-time

A pattern written at 140 BPM can be played back at 70 and read as half-time: the same hits, half the speed, a much heavier feel. The reverse works too, and it is often the fastest way to find a second section from one loop, without writing a new pattern.

Export at the tempo you actually want, not the one you happened to start with — [free freebeatstudio](https://freebeatstudio.com/) sets BPM on the same screen as the grid and downloads the one-bar loop as a WAV.
