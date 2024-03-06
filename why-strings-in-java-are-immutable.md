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

## `Why the strings are immutable`
### 1.`Helps to save a lot of memory space`
```java
String nameObject = "Mahesh";
String nameObject1 = "Mahesh";
```
* Consider the sample snippet above, Here in above even if two objects are available, Both are pointing to the same address thus preserving space. What it does is, It will check if the string is available in the `string-pool` it will point to a new reference to that new value else create a new string reference.

### 2.`It is used for security`
### 3.`Thread saftey`
