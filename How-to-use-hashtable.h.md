## How to use hashtable.h
### Table of contents
* Importing hashtable.h
* Initialising a hash table
* Inserting into a hash table
* Deleting from a hash table
* Finding from a hash table
* Clearing a hash table

### Importing hashtable.h
```c
#include "hashtable.h"
```

### Initialising a hash table
```c
Node ** newHashTable = createHashTable();
```

### Inserting into a hash table
```c
Node ** newHashTable = createHashTable();
Node * newNode = createNode("hello", "hi");
newHashTable = insertHashTable(newHashTable, newNode);
// If the key already exists, the content is overwritten.
```

### Deleting from a hash table
```c
Node ** newHashTable = createHashTable();
Node * newNode = createNode("hello", "hi");
newHashTable = insertHashTable(newHashTable, newNode);
newHashTable = deleteHashTable(newHashTable, "hello");
```

### Finding from a hash table
```c
Node ** newHashTable = createHashTable();
newHashTable = insertHashTable(newHashTable, newNode);
Node * found = findHashTable(newHashTable, "hello");
if(found == NULL) {
    //Unable to find node with "hello" key
}else{
    //Able to find node with "hello" key
}
// Refer to linkedlist.h on how to read and modify a Node.
```

### Clearing a hash table
```c
Node ** newHashTable = createHashTable();
newHashTable = insertHashTable(newHashTable, newNode);
newHashTable = clearHashTable(newHashTable);
```
