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
char key[255];
getNodeKey(newNode, key);
printf("%s\n", key);

// Output:
// hello
```

### Get content from node
```c
Node * newNode = createNode("hello", "hi");
char content[255];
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
head = addNode(head, createNode("hello", "hi"));
Node * found = findNode(head, "hello");

char content[255];
getNodeContent(found, content);
printf("%s\n", content);

// Output:
// hi
```
```c 
Node * head = NULL;
head = addNode(head, createNode("hello", "hi"));
Node * found = findNode(head, "goodbye");

char content[255];
getNodeContent(found, content);
printf("%s\n", content);

// Output:
// 
```