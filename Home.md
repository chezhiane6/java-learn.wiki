Welcome to the java-learn Elan wiki!

**Lambda**
1.A lambda expression is an anonymous function.
2.A function that doesn't have a name and doesn't belong to any class

Java Method vs Lambda Function
1. Method Name - No Name Because Anonymous class and don't care of the name.
2. Parameter - Parameter
3. Body - Body
4. Return - No Return Type (Java 8 compiler is able to infer the return type)

*Where to use the Lambdas in Java*
1. To create your own *functional Interface*
2. Use the predefined functional interface provided by Java

An interface with only single abstract method is called functional interface(or Single Abstract method interface) for example Runnable, Callable, Action Listener etc...

To Use Function Interface:
Pre Java 8: We create anonymous inner class
Post Java 8: You can use lambda expression instead of anonymous inner classes.
