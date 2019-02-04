# Hash Tables
Are a way of storing key value pairs. The heart of a hash table has an array or linked list behind it which stores the key value pairs. 
The key to hash tables is the hashing function. The hash function takes a key value and returns an index. 
It works by hashing the input value and assigning it an index value. If there are duplicates key inputs to index outputs, then the values are linked by a linked list off of that index. This way when you search for a value you know exactly what the location of the key is and you can do a simple lookup which prevents you from having to do a linear search. 

### Reasons for Hashmaps
* They hold unique values

### Hashing
Hashing should always be deterministic. Meaning that there cannot be any ounce of randomness. An input should have the same output 100% of the time. 

### Collisions 
One or more key hashes to the same index. If this happens it can be resolved by storing the key value pair as a node in a linked list. Indices in a hashmap are often referred to as buckets for this reason. 


### Methods
add() -> Used when adding a new key/value pair to a hash table, sends the key to be hashed and adds the key/value pair to the index returned form the hashing. 
find() -> Takes a key, gets the hash and goes to the index location returned from the hash. 
contains() -> Takes a key and returns a boolean on whether the key exists in the hashtable. 
getHash() -> Takes a key as a string, runs the hashing algorithm and then returns an index where the key/value pair should be 