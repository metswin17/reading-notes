A hash table is like a storage room with numbered compartments. Instead of searching every compartment, a hash function determines where an item should be stored.

Hash tables store key-value pairs and provide average O(1) lookup, insertion, and deletion.

When two keys map to the same location, it is called a collision. One way to handle collisions is separate chaining, where multiple entries are stored in the same bucket.

Hash tables are useful for caching, dictionaries, and quickly retrieving information.