## How to use linkedlist.h

### Table of contents
* Importing linkedlist.h
* Structure of node
* Initialising a linked list
* Creating a node
* Get key from node
* Get content from node
* Adding a node to a linked list
* Finding a node in a linked list
* Deleting a node in a linked list
* Iterating through a linked list
* Clearing a linked list
* Printing a linked list
* Modifying the content of a node
* Printing a node

### Importing linkedlist.h
```c
#include "linkedlist.h"
```

### Structure of node
```c
typedef struct NodeStruct {
    char key[MAX_SIZE]; // Identifies the node
    char content[MAX_SIZE]; // Contains the data
    struct NodeStruct * next;
}Node;
```

### Initialising a linked list
```c
Node * head = NULL;
```

### Creating a node
```c
Node * newNode = createNode("hello", "hi");
```
```c
char * key = "hello";
char * content = "hi";
Node * newNode = createNode(key, content);
```

### Get key from node
```c
Node * newNode = createNode("hello", "hi");
char key[256];
getNodeKey(newNode, key);
printf("%s\n", key);

// Output:
// hello
```

### Get content from node
```c
Node * newNode = createNode("hello", "hi");
char content[256];
getNodeContent(newNode, content);
printf("%s\n", content);

// Output:
// hi
```

### Adding a node to a linked list
```c
Node * head = NULL;
head = addNode(head, createNode("hello", "hi"));
```
```c
Node * head = NULL;
Node * newNode = createNode("hello", "hi");
head = addNode(head, newNode);
```

### Finding a node in a linked list
```c 
Node * head = NULL;
char content[256];
head = addNode(head, createNode("hello", "hi"));

Node * found = findNode(head, "hello");
getNodeContent(found, content);
printf("%s\n", content);

Node * notfound = findNode(head, "goodbye");
getNodeContent(notfound, content);
printf("%s\n", content);

// Output:
// hi
// 
```

### Deleting a node in a linked list
```c
Node * head = NULL;
head = addNode(head, createNode("hello", "hi"));
head = deleteNode(head, "hello");

Node * found = findNode(head, "hello");

char content[256];
getNodeContent(found, content);
printf("%s\n", content);

// Output:
//
```

### Iterating through a linked list
```c
Node * head = NULL;
head = addNode(head, createNode("1", "hi"));
head = addNode(head, createNode("2", "hi"));
head = addNode(head, createNode("3", "hi"));
head = addNode(head, createNode("4", "hi"));
head = addNode(head, createNode("5", "hi"));
head = addNode(head, createNode("6", "hi"));

Node * curr;
for(curr = head; curr != NULL; curr=curr->next){
    printf("A");
}

// Output
// AAAAAA

```

### Clearing a linked list
```c
Node * head = NULL;
head = addNode(head, createNode("hello", "hi"));
head = clearAll(head);

Node * curr;
for(curr = head; curr != NULL; curr=curr->next){
    printf("A");
}

// Output
// 
```

### Printing a linked list
```c
Node * head = NULL;
head = addNode(head, createNode("1", "hi"));
head = addNode(head, createNode("2", "hi"));
printAll(head);

// Output
// 2: hi
// 1: hi
```

### Modifying the content of a node
```c
Node * newNode = createNode("hello", "hi");
char buffer[256];
getNodeContent(newNode, buffer);
printf("Before: %s\n", buffer);

newNode = modifyNode(newNode, "goodbye");
getNodeContent(newNode, buffer);
printf("After: %s\n", buffer);

// Output
// Before: hi
// After: goodbye
```

### Freeing a node
```c
Node * newNode = createNode("hello", "hi");
freeNode(newNode);
```

### Printing a node
``` c
Node * newNode = createNode("hello", "hi");
printNode(newNode);

// Output
// hello: hi
```