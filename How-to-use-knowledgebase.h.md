## How to use knowledgebase.h
### Table of contents
* Importing knowledgebase.h
* Initialising a knowledge base
* Inserting into knowledge base
* Searching knowledge base
* Clearing knowledge base


### Importing knowledgebase.h
```c
#include "knowledgebase.h"
```

### Initialising a knowledge base
```c
KnowledgeBase * kb = createKnowledgeBase();
```

### Inserting into knowledge base
```c
KnowledgeBase * kb = createKnowledgeBase();
Node * newNode = createNode("SIT", "school");
kb = insertKnowledgeBase(kb, "who", newNode);
kb = insertKnowledgeBase(kb, "where", newNode);
kb = insertKnowledgeBase(kb, "how", newNode);
//Only intent of "who", "where", and "how" is accepted.
```

### Searching knowledge base
```c
KnowledgeBase * kb = createKnowledgeBase();
kb = insertKnowledgeBase(kb, "who", newNode);
Node * found = searchKnowledgeBase(kb, "who", "SIT");
if(found == NULL) {
    //Unable to find node under "who" with "SIT" key
}else{
    //Able to find node under "who" with "SIT" key
}
// Refer to linkedlist.h on how to read and modify a Node.
```
### Clearing knowledge base
```c
KnowledgeBase kb = createKnowledgeBase();
kb = clearKnowledgeBase(kb);
```
