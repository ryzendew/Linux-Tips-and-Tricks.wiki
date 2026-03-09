# Java Study Notes - Exam Preparation Guide

Quick reference for all Java topics. Use for tests and quizzes!

---

## Table of Contents
1. [Variables & Data Types](#1-variables--data-types)
2. [Operators](#2-operators)
3. [Control Flow](#3-control-flow)
4. [Methods](#4-methods)
5. [Arrays](#5-arrays)
6. [OOP Concepts](#6-oop-concepts)
7. [Inheritance & Polymorphism](#7-inheritance--polymorphism)
8. [Interfaces & Abstract Classes](#8-interfaces--abstract-classes)
9. [Exception Handling](#9-exception-handling)
10. [Collections](#10-collections)
11. [Generics](#11-generics)
12. [Lambda Expressions & Streams](#12-lambda-expressions--streams)
13. [Common Methods Quick Reference](#13-common-methods-quick-reference)
14. [Syntax Rules Summary](#14-syntax-rules-summary)
15. [Common Errors](#15-common-errors)

---

## 1. Variables & Data Types

### Primitive Types
| Type | Size | Default | Range |
|------|------|---------|-------|
| `int` | 32-bit | 0 | -2.1B to 2.1B |
| `double` | 64-bit | 0.0 | ±1.7e308 |
| `boolean` | 1-bit | false | true/false |
| `char` | 16-bit | '\u0000' | 0 to 65,535 |
| `long` | 64-bit | 0L | ±9.2 quintillion |
| `float` | 32-bit | 0.0f | ±3.4e38 |
| `byte` | 8-bit | 0 | -128 to 127 |
| `short` | 16-bit | 0 | -32,768 to 32,767 |

### Variable Declaration
```java
int age = 25;              // Basic
final int MAX = 100;       // Constant
String name = "Alice";     // Reference type
int[] numbers = {1, 2, 3}; // Array
var x = 10;               // Java 10+ type inference
```

### Type Conversion
```java
// Implicit (widening)
int i = 100;
long l = i;

// Explicit (narrowing)
double d = 100.5;
int i2 = (int) d;  // 100

// String conversions
int x = Integer.parseInt("42");
double y = Double.parseDouble("3.14");
String s = String.valueOf(42);
```

---

## 2. Operators

### Arithmetic
```
+   -   *   /   %   // Basic
++  --                // Increment/decrement
+=  -=  *=  /=  %=    // Compound assignment
```

### Comparison
```
==  !=  >  <  >=  <=     // Returns boolean
```

### Logical
```
&&  // AND
||  // OR
!   // NOT
```

### Bitwise
```
&   |   ^   ~   // AND, OR, XOR, NOT
<<  >>  >>>     // Left shift, right shift, unsigned right shift
```

### Ternary
```java
String result = (age >= 18) ? "Adult" : "Minor";
```

### Operator Precedence (PEMDAS)
1. Parentheses `()`
2. Unary `! ++ --`
3. Multiplicative `* / %`
4. Additive `+ -`
5. Shift `<< >> >>>`
6. Comparison `< > <= >= instanceof`
7. Equality `== !=`
8. Bitwise AND `&`
9. Bitwise XOR `^`
10. Bitwise OR `|`
11. Logical AND `&&`
12. Logical OR `||`
13. Ternary `? :`
14. Assignment `= += -= etc`

---

## 3. Control Flow

### If-Else
```java
if (condition) {
    // code
} else if (condition2) {
    // code
} else {
    // code
}
```

### Switch (Traditional)
```java
switch (variable) {
    case value1:
        // code
        break;
    case value2:
        // code
        break;
    default:
        // code
}
```

### Switch Expression (Java 14+)
```java
String result = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday";
    case 6, 7 -> "Weekend";
    default -> "Invalid";
};
```

### For Loop
```java
// Traditional
for (int i = 0; i < 10; i++) {
    // code
}

// Enhanced for-each
for (Type item : collection) {
    // code
}
```

### While Loop
```java
while (condition) {
    // code
}

do {
    // code (runs at least once)
} while (condition);
```

### Loop Control
- `break` - Exit loop completely
- `continue` - Skip to next iteration

---

## 4. Methods

### Method Structure
```java
[access] [static] [final/abstract] <returnType> <name>(params) [throws]
```

### Examples
```java
public static void main(String[] args) { }  // Entry point

public int add(int a, int b) {               // With params & return
    return a + b;
}

public void greet(String name) {             // void return
    System.out.println("Hello, " + name);
}

public static <T> T max(T a, T b) {         // Generic method
    return (a.compareTo(b) > 0) ? a : b;
}
```

### Method Overloading
Same method name, different parameters:
```java
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
int add(int a, int b, int c) { return a + b + c; }
```

---

## 5. Arrays

### Declaration & Initialization
```java
int[] arr = new int[5];              // Size 5, default 0
int[] arr2 = {1, 2, 3, 4, 5};        // Initialize with values
int[][] matrix = {{1,2}, {3,4}};     // 2D array
```

### Common Operations
```java
arr.length              // Get length
arr[0]                  // Access element (0-indexed)
Arrays.sort(arr)        // Sort
Arrays.toString(arr)    // Convert to string
Arrays.fill(arr, 0)    // Fill with value
Arrays.copyOf(arr, 10) // Copy with new size
```

### Array Processing
```java
// Sum of array
int sum = 0;
for (int num : arr) sum += num;

// Find max
int max = arr[0];
for (int i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
}

// Enhanced for
for (Type item : arr) {
    // process item
}
```

---

## 6. OOP Concepts

### Class Structure
```java
public class ClassName {
    // Static variables
    private static int count;
    
    // Instance variables (fields)
    private String name;
    protected int age;
    
    // Constructors
    public ClassName() { }
    public ClassName(String name) { this.name = name; }
    
    // Methods
    public void method() { }
    
    // Getters/Setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

### Access Modifiers
| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| `public` | ✓ | ✓ | ✓ | ✓ |
| `protected` | ✓ | ✓ | ✓ | ✗ |
| `default` | ✓ | ✓ | ✗ | ✗ |
| `private` | ✓ | ✗ | ✗ | ✗ |

### The Four Pillars
1. **Encapsulation** - Hide data, expose only necessary
2. **Inheritance** - Child inherits from parent
3. **Polymorphism** - Same interface, different behavior
4. **Abstraction** - Hide complexity

---

## 7. Inheritance & Polymorphism

### Inheritance
```java
class Parent {
    public void method() { }
}

class Child extends Parent {
    // Inherits method() automatically
    
    @Override
    public void method() {  // Override parent method
        // new implementation
    }
}
```

### super Keyword
```java
super();           // Call parent constructor
super.method();    // Call parent method
```

### Polymorphism
```java
Parent obj = new Child();  // Reference type Parent, object Child
obj.method();              // Calls Child's implementation
```

### @Override Annotation
- Marks method as overriding parent method
- Compiler checks for errors

---

## 8. Interfaces & Abstract Classes

### Interface
```java
interface InterfaceName {
    void method1();                    // Abstract
    default void method2() { }         // Java 8+
    static void method3() { }          // Java 8+
}

class Impl implements InterfaceName {
    @Override
    public void method1() { }
}
```

### Abstract Class
```java
abstract class AbstractClass {
    abstract void abstractMethod();    // No body
    void regularMethod() { }          // Has body
}
```

### Key Differences
| Interface | Abstract Class |
|-----------|---------------|
| Multiple allowed | Single only |
| No constructor | Can have constructor |
| All abstract-J (preava 8) | Has regular methods |
| No state | Can have instance variables |

---

## 9. Exception Handling

### Try-Catch Block
```java
try {
    // Code that might throw exception
} catch (ExceptionType1 e) {
    // Handle ExceptionType1
} catch (ExceptionType2 e) {
    // Handle ExceptionType2
} finally {
    // Always executes
}
```

### Common Exceptions
- `NullPointerException` - Using null object
- `ArrayIndexOutOfBoundsException` - Invalid index
- `ArithmeticException` - Math errors (division by zero)
- `ClassCastException` - Invalid casting
- `NumberFormatException` - Invalid number string
- `IOException` - I/O errors

### Throwing Exceptions
```java
throw new ExceptionType("message");

public void method() throws IOException { }
```

### Custom Exception
```java
public class MyException extends Exception {
    public MyException() { }
    public MyException(String msg) { super(msg); }
}
```

---

## 10. Collections

### List Implementations
```java
List<Type> arrayList = new ArrayList<>();   // Fast random access
List<Type> linkedList = new LinkedList<>(); // Fast insert/delete
```

### Set Implementations
```java
Set<Type> hashSet = new HashSet<>();      // No order, fast
Set<Type> treeSet = new TreeSet<>();      // Sorted
Set<Type> linkedHashSet = new LinkedHashSet<>(); // Insertion order
```

### Map Implementations
```java
Map<K, V> hashMap = new HashMap<>();        // No order
Map<K, V> treeMap = new TreeMap<>();        // Sorted by key
Map<K, V> linkedHashMap = new LinkedHashMap<>(); // Insertion order
```

### Common Collection Methods
```java
list.add(item);          // Add
list.remove(item);       // Remove
list.size();             // Count
list.contains(item);     // Check existence
list.get(index);         // Get by index
map.put(key, value);     // Add/update
map.get(key);            // Get by key
map.containsKey(key);    // Check key
```

---

## 11. Generics

### Generic Class
```java
class Box<T> {
    private T content;
    public void set(T content) { this.content = content; }
    public T get() { return content; }
}

// Usage
Box<String> stringBox = new Box<>();
Box<Integer> intBox = new Box<>();
```

### Generic Method
```java
public static <T> void print(T item) {
    System.out.println(item);
}

public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}
```

### Wildcards
```java
void read(List<? extends Number> list) { }  // Read-only
void write(List<? super Integer> list) { }   // Write-only
```

---

## 12. Lambda Expressions & Streams

### Lambda Syntax
```java
() -> expression                           // No params
param -> expression                        // One param
(a, b) -> expression                       // Multiple params
(a, b) -> { /* statements */ return x; }  // Block
```

### Common Functional Interfaces
| Interface | Method | Use |
|-----------|--------|-----|
| `Predicate<T>` | `test(T)` | Returns boolean |
| `Function<T,R>` | `apply(T)` | Transform |
| `Consumer<T>` | `accept(T)` | Process |
| `Supplier<T>` | `get()` | Provide |
| `UnaryOperator<T>` | `apply(T)` | Transform |

### Stream Operations
```java
// Creation
Stream.of(1,2,3)
list.stream()
Arrays.stream(array)

// Intermediate
.filter(predicate)   // Keep matching
.map(function)       // Transform
.sorted()            // Sort
.distinct()          // Remove duplicates
.limit(n)            // Take first n

// Terminal
.forEach(consumer)  // Process each
.collect(list)      // Collect to list
.count()             // Count
.reduce(acc)         // Combine
.toArray()           // To array
```

### Method References
```java
list.forEach(System.out::println);
list.stream().map(String::toUpperCase);
Function<String, Integer> parser = Integer::parseInt;
Supplier<ArrayList<String>> sup = ArrayList::new;
```

---

## 13. Common Methods Quick Reference

### String Methods
```java
str.length()
str.charAt(index)
str.substring(start, end)
str.indexOf(char)
str.replace(old, new)
str.split(regex)
str.toUpperCase()
str.toLowerCase()
str.trim()
str.equals(other)           // Don't use == for strings!
str.equalsIgnoreCase(other)
str.contains(substring)
str.startsWith(prefix)
str.isEmpty()
```

### Math Methods
```java
Math.max(a, b)
Math.min(a, b)
Math.abs(value)
Math.sqrt(value)
Math.pow(base, exp)
Math.floor(value)
Math.ceil(value)
Math.round(value)
Math.random()              // 0.0 to 1.0
Math.PI
Math.E
```

### Array Methods
```java
Arrays.sort(array)
Arrays.toString(array)
Arrays.fill(array, value)
Arrays.copyOf(array, newLength)
Arrays.binarySearch(array, key)
Arrays.equals(arr1, arr2)
```

---

## 14. Syntax Rules Summary

### Naming Conventions
- **Classes**: PascalCase (`MyClass`)
- **Variables**: camelCase (`firstName`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_SIZE`)
- **Methods**: camelCase with verb (`calculateTotal()`)
- **Packages**: lowercase (`com.example.myapp`)

### Reserved Keywords (Cannot Use)
```
abstract, assert, boolean, break, byte, case, catch,
char, class, const, continue, default, do, double,
else, enum, extends, final, finally, float, for,
goto, if, implements, import, instanceof, int, interface,
long, native, new, package, private, protected, public,
return, short, static, strictfp, super, switch, synchronized,
this, throw, throws, transient, try, void, volatile, while
```

### Code Structure Order
1. Package declaration
2. Imports
3. Class declaration
4. Static variables
5. Instance variables
6. Constructors
7. Methods
8. Inner classes

### Important Syntax Rules
- Every statement ends with `;`
- Curly braces `{ }` define blocks
- Arrays use square brackets `[]`
- Class names start with uppercase
- File name must match public class name

---

## 15. Common Errors

### NullPointerException
```java
// Problem
String str = null;
str.length();  // NPE!

// Fix
if (str != null) { str.length(); }
```

### ArrayIndexOutOfBoundsException
```java
// Problem
int[] arr = {1, 2, 3};
arr[3];  // Index doesn't exist!

// Fix - always check bounds
for (int i = 0; i < arr.length; i++) { }
```

### ClassCastException
```java
// Problem
Object obj = "Hello";
Integer num = (Integer) obj;

// Fix - use instanceof
if (obj instanceof Integer) { Integer num = (Integer) obj; }
```

### ConcurrentModificationException
```java
// Problem - modifying while iterating
for (String s : list) {
    list.remove(s);  // CME!
}

// Fix - use iterator
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (condition) it.remove();
}
```

### Comparing Strings
```java
// Wrong - compares references
if (str1 == str2)

// Correct - compares values
if (str1.equals(str2))

// For null-safe comparison
if ("value".equals(str))  // Safe!
```

---

## Quick Reference Card

### Primitive Types
`int, double, boolean, char, long, float, byte, short`

### Access Modifiers
`public, protected, default, private`

### Collection Types
`List, Set, Map, Queue`

### Loop Types
`for, while, do-while, enhanced for`

### OOP Keywords
`class, extends, implements, abstract, interface, new, this, super`

### Exception Keywords
`try, catch, finally, throw, throws`

### Common Regex Patterns
```
\\d     - Digit [0-9]
\\w     - Word [a-zA-Z0-9_]
\\s     - Whitespace
.       - Any character
*       - 0 or more
+       - 1 or more
?       - 0 or 1
^       - Start of string
$       - End of string
```

---

## Exam Tips

1. **Know your primitives** - Sizes, ranges, defaults
2. **Master loops** - for, while, do-while, for-each
3. **Understand OOP** - All four pillars
4. **Know the difference** - Interface vs abstract class
5. **Practice exceptions** - try-catch-finally
6. **Know collections** - When to use List vs Set vs Map
7. **Understand generics** - Type safety
8. **Lambda basics** - Syntax and common functional interfaces
9. **String comparison** - Use .equals(), not ==
10. **Array vs ArrayList** - Fixed vs dynamic size

---

*Good luck on your exam! 🎯*
