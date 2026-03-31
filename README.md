# Cuckoo Hashing Implementation

This project implements **Cuckoo Hashing**, a hashing technique used to resolve collisions efficiently using multiple hash functions.

## Features

* Collision handling using Cuckoo Hashing
* Fast lookup (O(1) average)
* Insertion with relocation (kicking mechanism)
* Simple and efficient hashing approach

## How It Works

* Uses two hash functions
* Each key can be placed in one of two possible positions
* If a position is occupied, the existing key is “kicked out” and reinserted

## Tech Used

* C++ / Python (depending on your implementation)
* Standard libraries

## How to Run

### For C++:

```id="3hpx5z"
g++ cuckoo.cpp -o cuckoo
./cuckoo
```

### For Python:

```id="8whmji"
python cuckoo.py
```

## Author

Saurabh Krishnan
