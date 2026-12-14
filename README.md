# Description

An experimental frame and packet mangler written from scratch in C++20 for personal learning and academic experimentation, without third-party protocol libraries.

Current focus areas include raw header parsing, endianness conversion, checksum handling, and controlled field mutations, with the rest of the design evolving iteratively as experiments progress.
# compilation

- ```cmake -B build -G Ninja```
- ```cd build```
-  ```ninja```