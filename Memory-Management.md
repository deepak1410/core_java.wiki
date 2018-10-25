### Types of Memory in JVM

**Heap**
* primitive objects,
* references,

* static variables
* static objects
* reference to classes

* permGen: space for class loaders

**Stack:**
* local primitive variables
* method parameters

**Method Area(part of the heap):**
* compiled class files
* classes are loaded as part of the classloader
	
**Native memory:**
* Language specific code resides(e.g. socketConnection)
	
**PC Register:**
* Sequence of instruction which needs to be executed next
* 1 PC register per thread

**Young-Genration and Old-Generation heap area**

### Garbage Collector
**Steps:**
* Marking
* Normal Deletion
* Deletion with Compacting

**Garbage Collector Types:**
* Serial GC
* Parallel FC
* Mostly Concurrent GC



