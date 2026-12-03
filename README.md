# Sorting Algorithms in Python

A learning collection demonstrating five classic comparison-based sorting algorithms.

## Requirements

Python 3; standard library.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/Sorting-Algorithms-Python.git
cd Sorting-Algorithms-Python
python src/main.py
```

## Features and usage

The driver runs bubble, selection, insertion, quick and merge sort on independent copies of [64,25,12,22,11]. Expected ascending result: [11,12,22,25,64]. Typical time complexity: bubble/selection/insertion O(n²), quick average O(n log n) and worst O(n²), merge O(n log n).

## Project structure

src/main.py — demonstration; src/bubble_sort.py, selection_sort.py, insertion_sort.py, quick_sort.py and merge_sort.py — algorithm modules.

## Limitations and development notes

The demo is not a benchmark. Add cases for empty arrays, duplicates, negative numbers and already sorted inputs; stability and memory usage depend on implementation.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
