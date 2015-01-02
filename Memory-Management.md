C++
===
* When possible, prefer objects allocated on the stack over those allocated on the heap.
* For objects that must be allocated on the heap, I should probably use some form of smart pointers.

Cocos2d-X
=========
* Use static constructors whenever possible (whenever a class inherits from CCObject).

Questions
=========
* What is best practice here?  When I have a class that isn't necessarily a CCObject, do move people make it inherit from CCObject _anyway_ just to take advantage of Cocos2d-x's auto release pool?  Or do people just use smart pointers for those objects?