C++
===
* When possible, prefer objects allocated on the stack over those allocated on the heap.
* For objects that must be allocated on the heap, I should probably use some form of smart pointers.
* Stack-allocated class member objects can be initialized in a _member initializer list_.

Cocos2d-X
=========
* Use static constructors whenever possible (whenever a class inherits from CCObject).

Questions
=========
* What is best practice here?  When I have a class that isn't necessarily a CCObject, do move people make it inherit from CCObject _anyway_ just to take advantage of Cocos2d-x's auto release pool?  Or do people just use smart pointers for those objects?
* There are many examples in the code base of a heap-allocated object gets created in one class for use in another.  This results in that heap-allocated object being deleted in a class other than the one in which it was created.  In other words, `new` and corresponding `delete` calls are seemingly scattered throughout the code base, making it difficult to tell (by sight) if there is a potential memory leak.  What is the best way to avoid this problem?