## Overview

**When finally block will not be executed**
* When exception is thrown in finally block
* When JVM crashes or when System.exit() is called

**Is try without catch allowed**
* yes, but finally must be there
* try without catch and finally is not allowed.

## try with resources
try with resources is used to reduce the lines of code used to write while working with some of the resource related tasks.
It works for those classes which implements AutoClosable interface. e.g. BufferredReader

**Before Java-7**

`try{
	//open resources like File, Database connection, Sockets etc
} catch (FileNotFoundException e) {
	// Exception handling like FileNotFoundException, IOException etc
}finally{
	// close resources
}`

**From Java-7**
`try (BufferedReader br = new BufferedReader(new FileReader(
				"C:\\dpk.txt"))) {
			System.out.println(br.readLine());
		} catch (IOException e) {
			e.printStackTrace();
		}`

## Exception Handling best practices
* Never hide Exception. At least log them
* Do not use Exception handling for Flow control. They have significant performance impact
* Think about user to give error message and think about support developer what information to log
* Try to make the custom exception as Unchecked exception
* Have Global exception handling
* Try to avoid exception handling at lower level of application.

## Some common Exception Handling questions
* What is difference between Error and Exception 
* What is the Exception Handling Hierarchy 
* Difference between runtime exception and checked exception?
* When should we use Checked Exceptions?
* What does Exception propagation mean?
* Why should type 'Exception' not be catched?
* What are the best practices of Exception Handling?
* How do you create a custom exception - checked and unchecked?
* Is try without catch and finally allowed?
* When is finally block NOT executed?