# Majority-Zero Gray Code — Interactive Walkthrough

An interactive visualization of the Majority-Zero (MZ) adaptive Gray code's recursive structure.

**[View the live demo →](https://lps3.github.io/mz-gray-code-demo/)**

## What is this?

The MZ Gray code is constructed by a greedy algorithm: at each step, flip the bit with the lowest *onesCount* (number of visited words where that bit is 1), breaking ties by leftmost index.

This demo lets you step through the algorithm for any dimension n (3–8) and see:

- The change sequence with color-coded recursive phases
- The onesCount tracker updating in real time
- A binary grid showing visited/unvisited codewords
- The 5-part recursive decomposition: `[0] · c(n-1)+1 · [0] · σ(c(n-2)) · [2] · τ(p(n-1))`

## How to use

1. Pick a dimension (n = 3 to 8)
2. Use **Step** / **Back** to walk through one transition at a time
3. Use **Play** for auto-advance
4. Watch how onesCount drives bit selection at each step

## Author

Lewis Schrock — Williams College, May 2026
