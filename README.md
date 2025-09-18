# M3-Project-1-Sorting-Algorithms
# Sorting Algorithm Performance Test

## Overview
This program is testing five different sorting algorithms into one piece of code. They are tested with extremely large data sets that cause a long run time for some, and the point is to show which algorithms are better for a specific task.The five sorting methods are called Insertion Sort, Bubble Sort, Merge Sort, Quick Sort, and Radix Sort. The data being tested can range from 1,000 to 10 million numbers, so you should be running multiple trials and averaging the results for accuracy. Algorithms with a 20 min or longer runtime will be stopped due to excessive memory/time.

## Requirements to run the code
- Python 3
- Make sure the following modules are installed: `random`, `time`

## How to Run the Code
1. You can copy/paste the code into your preffered software OR 
2. Save the notebook directly from this repository `sorting_performance.py`
3. Execute the file in any open IDE for python : `python sorting_performance.py`

## Test guidelines
- Dataset sizes: 1,000, 10,000, 100,000, 1,000,000, 10,000,000 integers
- Integer range: 0 to 2,147,483,647
- Each algorithm runs 5 times per dataset size
- Slowest time is discarded, remaining 4 are averaged
- Algorithms exceeding 20 minutes are terminated
- Please allow excessive time for this code to run properly and be tested 

## Output Format
The result of the different algorithms are shown in the following order:
```python
{
    1000: {
        'insertion_sort': 0.001234,
        'bubble_sort': 0.002345,
        'merge_sort': 0.000567,
        'quick_sort': 0.000432,
        'radix_sort': 0.000678
    },
    10000: {...},
    ...
}
```

***** PLEASE NOTE that the output times is shown in seconds. If the output ran longer than 20 minutes then it is shown as "> 20 m".

## Performance Notes
- Close other applications during testing
- O(n²) algorithms may timeout on larger datasets!!!!!
- Results vary based on system specifications
