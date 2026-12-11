# Assessment Week 2

## 1. Assignment Overview

Complete the following five JavaScript challenges. They are designed to test your understanding of JavaScript fundamentals, functions, arrays, objects, DOM manipulation, events and basic browser storage.

Each challenge should be completed independently using HTML, CSS and JavaScript where necessary.

## CHALLENGE 1 – Learner's Performance Calculator

Difficulty: Easy

**Concepts:*Variables, operators, functions, conditionals and DOM manipulation.

### **Task**

Create a simple Learner's performance calculator that accepts a Learner's name and scores in three modules.

### **Requirements**

1. Accept the Learner's name.
2. Accept marks for three modules.
3. Calculate the total marks.
4. Calculate the average score.
5. Determine the Learner's grade using the following scale:

| Average  | Grade |
| -------- | ----- |
| 80–100   | A     |
| 70–79    | B     |
| 60–69    | C     |
| 50–59    | D     |
| Below 50 | F     |

6. Display the Learner's name, total, average and grade on the webpage.
7. Prevent users from entering marks below 0 or above 100.
8. Display an appropriate error message when invalid information is entered.

### **Expected Output**

A Learner results summary displayed dynamically after clicking a Calculate button.

## **CHALLENGE 2 – Interactive Employee Directory**

**Difficulty:** Easy

**Concepts:** Arrays, objects, loops, functions and DOM manipulation.

### **Task**

Create a simple employee directory for VerveAI.co using JavaScript.

Start with the following employee information:

```
const employees = [
    {
        name: "John",
        department: "Engineering",
        position: "Frontend Developer"
    },
    {
        name: "Sarah",
        department: "Marketing",
        position: "Marketing Officer"
    },
    {
        name: "David",
        department: "Engineering",
        position: "Backend Developer"
    },
    {
        name: "Mary",
        department: "Human Resources",
        position: "HR Assistant"
    }
];
```

### **Requirements**

1. Display all employees on a webpage.
2. Display their names, departments and positions.
3. Add a search field to search for employees by name.
4. Add a department filter.
5. Display a message when no employee matches the search.
6. Display the total number of employees.

### **Expected Output**

An interactive employee directory that updates when users search or filter employees.

## **CHALLENGE 3 – VERVEAI.CO Contact Form Validator**

**Difficulty:** Easy to Intermediate

**Concepts:** Events, DOM manipulation, conditionals and input validation.

### **Task**

Develop a contact form for the VerveAI.co website.

The form should contain:

1. Full name
2. Email address
3. Phone number
4. Subject
5. Message

### **Requirements**

1. Ensure all fields are completed.
2. Check that the email address has a valid format.
3. Ensure the phone number contains only valid digits, allowing an optional leading `+`.
4. Ensure the message contains at least 10 characters.
5. Display appropriate error messages for invalid fields.
6. Display a success message when all inputs are valid.
7. Clear the form after successful submission.

**Important:** You do not need to connect the form to a real backend or send actual emails. Focus on frontend validation.

### **Expected Output**

A functional contact form that validates user information and provides feedback.

*Note: The text you provided mentions five challenges, but only Challenges 1, 2 and 3 are included in your message.*
