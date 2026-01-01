The `main` function is in "src/sysBootup.cpp".

A lot of classes in Pikmin 1 inherit from an intrusive linked list family of classes called "Nodes".  There is `ANode` (lowest base class), `CoreNode` (most common, extends `ANode`), `Node` (second most common, extents `CoreNode`), and a few other ones that only really serve one purpose.

