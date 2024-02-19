# What's this?
This is just a silly, simple project showing, how one could visualize Sorting algorithms using Processing.
Inspired by thousands of YouTube videos showing essentially the same thing... And I wanted to do something like that myself...

# [Downloads](https://github.com/ThexXTURBOXx/SortingVisualizer/releases)

# Controls
## General
| Key | Action |
| --- | --- |
| <kbd>+</kbd> | Increase actions per second by factor 2 |
| <kbd>-</kbd> | Decrease actions per second by factor 2 |
| <kbd>T</kbd> | Turn sound off/on (_Caution: Could be very loud, depending on your system settings_) |

## Algorithms
| Key | Algorithm | Worst case run time | Average case run time | Best case run time | in place (in situ) | stable |
| --- | --- | :---: | :---: | :---: | :---: | :---: |
| <kbd>I</kbd> | [Insertion Sort](https://en.wikipedia.org/wiki/Insertion_sort) | θ(n<sup>2</sup>) | θ(n<sup>2</sup>) | θ(n) | ✓ | ✓ |
| <kbd>M</kbd> | [Merge Sort](https://en.wikipedia.org/wiki/Merge_sort) | θ(n log(n)) | θ(n log(n)) | θ(n log(n)) |  | ✓ |
| <kbd>H</kbd> | [Heap Sort](https://en.wikipedia.org/wiki/Heapsort) | θ(n log(n)) | θ(n log(n)) | θ(n log(n)) | ✓ |  |
| <kbd>Q</kbd> | [Quick Sort](https://en.wikipedia.org/wiki/Quicksort) | θ(n<sup>2</sup>) | θ(n log(n)) | θ(n log(n)) | (✓) |  |
| <kbd>N</kbd> | [Bubble Sort](https://en.wikipedia.org/wiki/Bubble_sort) | θ(n<sup>2</sup>) | θ(n) | θ(n) | ✓ | ✓ |
| <kbd>S</kbd> | [Slow Sort](https://en.wikipedia.org/wiki/Slowsort) | θ(n<sup>log(n)/2</sup>) | θ(n<sup>log(n)/2</sup>) | θ(n<sup>log n/(2+e)</sup>) |  |  |
| <kbd>C</kbd> | [Comb Sort](https://en.wikipedia.org/wiki/Comb_sort) | θ(n<sup>2</sup>) | θ(n log(n)) | θ(n log(n)) | ✓ |  |
| <kbd>V</kbd> | [Cocktail/Shaker Sort](https://en.wikipedia.org/wiki/Cocktail_shaker_sort) | θ(n<sup>2</sup>) | θ(n) | θ(n) | ✓ | ✓ |
| <kbd>D</kbd> | [Stooge Sort](https://en.wikipedia.org/wiki/Stooge_sort) | θ(n<sup>2,71</sup>) | θ(n<sup>2,71</sup>) | θ(n<sup>2,71</sup>) |  |  |
| <kbd>F</kbd> | [Smooth Sort](https://en.wikipedia.org/wiki/Smoothsort) | θ(n log(n)) | θ(n log(n)) | θ(n) | ✓ |  |
| <kbd>B</kbd> | [Bogo Sort](https://en.wikipedia.org/wiki/Bogosort) | ∞ | θ(n n!) | θ(n) | ✓ |  |

# Also interesting and may be added in the future:
## [Miracle Sort](https://www.reddit.com/r/ProgrammerHumor/comments/ba55q2/i_present_you_the_miracle_sort/)
Miracle Sort could also be called "Quantum Bogo Sort", because it basically just waits, that a miracle happens. Like e.g. a [Geomagnetic Sun storm](https://en.wikipedia.org/wiki/Geomagnetic_storm) hitting the internals of the computer and swapping bits, so that the array is all of a sudden sorted.

## Non-comparison sorts
| Algorithm | Worst case run time | Average case run time | Best case run time | in place (in situ) | stable |
| --- | :---: | :---: | :---: | :---: | :---: |
| [Bucket Sort](https://en.wikipedia.org/wiki/Bucket_sort) | θ(n^2) | θ(n) | - |  | ✓ |
| [Counting Sort](https://en.wikipedia.org/wiki/Counting_sort) | θ(n+r) | θ(n+r) | - |  | ✓ |
| [Radix Sort](https://en.wikipedia.org/wiki/Radix_sort) | θ(d (n+k)) | θ(d (n+k)) | - |  | ✓ |

What those symbols mean:

| Symbol | Meaning |
| --- | --- |
| r | Maximum of the value range |
| d | Number of the largest number's digits |
| k | k-adic numbers |