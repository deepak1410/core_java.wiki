## Overview

**When finally block will not be executed**
* When exception is thrown in finally block
* When JVM crashes or when System.exit() is called

**Is try without catch allowed**
* yes, but finally must be there
* try without catch and finally is not allowed.

**try with resources**
try with resources is used to reduce the lines of code used to write while working with some of the resource related tasks.
It works for those classes which implements AutoClosable interface. e.g. BufferredReader

