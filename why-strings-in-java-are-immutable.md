## `What is meant by immutability `
* Consider the snippet 
```java
String nameObject = "Mahesh";
nameObject = "John"
```
![Untitled Diagram-Page-2 drawio](https://github.com/devrath/AndroidQuestionsAlchemy/assets/1456191/f4161d5f-b735-4575-b7da-984c87ccf81c)

* Here we can see `Mahesh` is pointing to a memory location.
* There is a new string "John" created in a new memory location.
* Then the nameObject will point to a new location that the `John` object is pointing.

## `Why this design choice is there`
In Java, strings are immutable, which means their values cannot be changed after they are created. There are several reasons for this design choice:

1. **Security:** Strings are widely used in Java, including in situations where security is crucial, such as in handling passwords. If strings were mutable, it could lead to potential security vulnerabilities. For example, an attacker might modify a string containing sensitive information.

2. **Thread Safety:** Immutable objects, including strings, are inherently thread-safe. Since their values cannot be changed, multiple threads can safely access and share string objects without the need for additional synchronization mechanisms.

3. **Caching and Optimization:** Java can take advantage of the immutability of strings for caching purposes. For example, when you concatenate two strings, Java can cache the result for better performance. This is possible because the concatenated string will always have the same value, given the same inputs.

4. **Hashcode Stability:** The immutability of strings ensures that their hashcodes remain constant throughout their lifetime. This is important for data structures that rely on hashcodes, such as hash tables and sets.

5. **Simplified Memory Management:** Immutable objects simplify memory management. Once a string is created, its value cannot be changed, reducing the chances of accidental modifications and making it easier for the Java Virtual Machine (JVM) to manage memory efficiently.

6. **API Design:** Immutability promotes a cleaner and more predictable API design. Since string objects cannot be modified, methods that operate on strings are less prone to unexpected side effects.

While immutability has its advantages, there are cases where mutable alternatives, such as `StringBuilder` or `StringBuffer`, are more suitable for certain operations that involve frequent modifications to a string. These classes provide mutable string buffers with methods for efficient string manipulation when necessary.