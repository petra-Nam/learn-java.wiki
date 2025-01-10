
## Discussion: Conditions in Java

### Today in Class: Understanding Conditions in Java

In today’s class, we covered the **different types of conditions** in Java, which are essential for controlling the flow of a program based on certain criteria. Here's a quick breakdown of what we learned:

### 1. **if Statements**
We started with the **`if` statement**, the simplest form of condition. It allows us to execute a block of code if a specific condition is `true`. Here's a quick example:

```java
if (score >= 90) {
    System.out.println("Grade: A");
}
```

If the `score` is 90 or greater, it will print `"Grade: A"`.

### 2. **if-else Statements**
Next, we explored the **`if-else`** statement, which lets us execute different blocks of code based on whether the condition is `true` or `false`. This gives us more flexibility:

```java
if (score >= 90) {
    System.out.println("Grade: A");
} else {
    System.out.println("Grade: Not A");
}
```

### 3. **else-if Statements**
We also learned about **`else-if`** statements, which are useful when we need to check multiple conditions one after the other. It’s a more efficient way to handle multiple conditions:

```java
if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 80) {
    System.out.println("Grade: B");
} else {
    System.out.println("Grade: C");
}
```

This way, we can handle several cases for the score, like `A`, `B`, and `C`.

### 4. **switch Statements**
Finally, we covered the **`switch` statement**, which is ideal when you need to check one variable against several potential values. It makes the code more readable and efficient compared to multiple `if-else` statements:

```java
switch (score) {
    case 90:
        System.out.println("Grade: A");
        break;
    case 80:
        System.out.println("Grade: B");
        break;
    default:
        System.out.println("Grade: F");
}
```

In this example, it checks the value of `score` and executes the corresponding case.

---

### Key Takeaways

- **`if`** is used for simple, one-condition checks.
- **`if-else`** lets us execute one block of code if the condition is true, and another if it's false.
- **`else-if`** is great when we have multiple conditions to check in sequence.
- **`switch`** is most useful when we need to check the value of a variable against several options.

Understanding these conditionals is crucial for writing flexible and efficient Java programs. Let’s continue practicing them in our assignments!


