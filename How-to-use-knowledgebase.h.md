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
kb = insertKnowledgeBase(kb, "who", "SIT", "school");
kb = insertKnowledgeBase(kb, "where", "SIT", "school");
kb = insertKnowledgeBase(kb, "how", "SIT", "school");
//Only intent of "who", "where", and "how" is accepted.
```

### Searching knowledge base
```c
KnowledgeBase * kb = createKnowledgeBase();
kb = insertKnowledgeBase(kb, "who", "SIT", "school");
Node * found = searchKnowledgeBase(kb, "who", "SIT");
// Refer to linkedlist.h on how to read and modify a Node.
```
### Clearing knowledge base
```c
KnowledgeBase kb = createKnowledgeBase();
kb = clearKnowledgeBase(kb);
```
