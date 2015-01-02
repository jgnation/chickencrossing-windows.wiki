C++
===
* When possible, prefer objects allocated on the stack over those allocated on the heap.
* For objects that must be allocated on the heap, I should probably use some form of smart pointers.

Cocos2d-X
=========
* Use static constructors whenever possible (whenever a class inherits from CCObject).