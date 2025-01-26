Nested conditions (also known as nested if-else statements) refer to the practice of placing one conditional statement (like if, else if, or else) inside another. This structure allows developers to evaluate multiple conditions in sequence and handle complex decision-making processes. Nested conditions are widely used when the outcome of one condition affects the evaluation of another.

In Java, nested conditions allow you to test a condition, and if it's true, evaluate further conditions. If the initial condition is false, the code proceeds to evaluate an alternate condition (if one exists). By using nested conditions, programmers can create logic that handles a wide variety of situations, providing different outputs or actions based on multiple criteria.

Syntax
The syntax of a basic nested condition in Java looks like this:

java
Copy
Edit
if (condition1) {
    if (condition2) {
        // Code to execute if condition1 and condition2 are true
    } else {
        // Code to execute if condition1 is true but condition2 is false
    }
} else {
    // Code to execute if condition1 is false
}
In this structure:

The outer if checks the first condition (condition1).
The inner if checks the second condition (condition2) only if the first condition is true.
The else handles the case when the first condition is false, and you can place further conditions inside it if needed.

Example: Ticket Price Calculator
https://github.com/petra-Nam/petra/blob/main/TicketPriceCalculator.java

Benefits of Nested Conditions
Flexibility: Nested conditions allow for handling complex decision-making in a structured manner.
Clarity: When well-structured, nested conditions can be easy to follow, enabling clear decision trees.
Precision: Nested conditions can ensure that each set of criteria is evaluated correctly before making a final decision.