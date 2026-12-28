# Mala — Mini AI Companion

## Project guide

Follow the Logic Lab conversation from a user reply to a rule based response. The output image shows what a session looks like.

[Open notebook](Rule%20Based%20AI%20ChatBot.ipynb)

```mermaid
flowchart LR
  A["User input"] --> B["Match a rule"] --> C["Next question"]
```

![Mala conversation](Mala_Chatbot_Output.png)

### Decode Labs Internship | Project 1 | Python

![Mala Project Cover](Mala_Project_Cover.png)

---

## Overview

**Mala** is an interactive Python chatbot developed as my first project during the **Decode Labs Internship**.

Instead of building a basic greeting bot, I wanted to create something that actually does something useful. Mala acts as a mini AI companion that guides users through a short **Logic Lab** — a conversational quiz where users practice programming logic, get instant feedback, and receive a final score.

The project combines multiple Python fundamentals into one complete, working application.

---

## What Mala Does

Mala presents three programming logic scenarios in a conversational format. The user does not write code — instead, they predict what a program should do and Mala evaluates the response.

**Example:**

```
Mala: A student gets 80 marks.
      If marks >= 50, the program prints 'Pass'.
      What should the program print?

User: Pass

Mala: Correct! Your logic is working.
```

At the end of the quiz, Mala calculates the score and displays a final performance message.

---

## Features

| Feature | Description |
|---------|-------------|
| Conversational Flow | Friendly greeting, introduction, and guided quiz experience |
| Logic Quiz | Three programming logic questions covering conditions, loops, and if/else |
| Answer Validation | Each response is checked and immediate feedback is given |
| Score Tracking | Correct answers tracked throughout, final score displayed |
| Input Handling | Inputs cleaned using `lower()` and `strip()` for consistent processing |
| Exit Handling | User can exit the conversation at any point |
| Invalid Input Handling | Unrecognized inputs receive an appropriate response |

---

## Sample Session

```
Assalam-o-Alaikum!
I'm Mala, your mini AI companion.
I can help you practice programming logic through a short Logic Lab.

Mala: Welcome to Logic Lab. I'll give you 3 small programming situations. Ready?

User: yes

Mala: Question 1
      A student gets 80 marks.
      If marks >= 50, the program prints 'Pass'.
      What should the program print?

User: Pass

Mala: Correct! Your logic is working.

...

Logic Lab completed!
Your Score: 3/3
You think like a programmer!
```

---

## Output

![Mala Chatbot Output](Mala_Chatbot_Output.png)

---

## How It Works

```
Start
  |
  v
Greeting and Introduction
  |
  v
User chooses to begin
  |
  v
Question 1  ->  Validate  ->  Feedback
  |
Question 2  ->  Validate  ->  Feedback
  |
Question 3  ->  Validate  ->  Feedback
  |
  v
Final Score and Performance Message
  |
  v
End
```

---

## Code Structure

The project is organized into two clear parts:

**Conversational Data**
A Python dictionary stores all chatbot messages, questions, correct answers, wrong-answer responses, score messages, and the exit message. This keeps content separate from logic.

**Program Logic**
A dedicated `quiz()` function handles the Logic Lab. A `while` loop manages the main conversation until the user exits.

---

## Concepts Used

```
Dictionaries        Functions           Variables
User input          String methods      if / elif / else
for loops           while loops         Conditional logic
Score tracking      Function calls      Input validation
```

---

## Technologies

| | |
|-|-|
| Language | Python |
| Environment | Jupyter Notebook |
| Internship | Decode Labs |

---

## Project Files

```
Mala-Logic-Lab/
|
|-- Mala_Logic_Lab.ipynb       # Complete implementation and execution
|-- Mala_Project_Cover.png     # Project cover image
|-- Mala_Chatbot_Output.png    # Screenshot of successful execution
`-- README.md                  # Project documentation
```

---

## Learning Outcomes

Through this project I strengthened my understanding of:

- Designing a complete program flow from the user's perspective
- Combining multiple Python concepts into one functional application
- Working with dictionaries to store and retrieve structured data
- Building conditional logic and validating user responses
- Using loops and functions together effectively
- Handling and cleaning user input

The most important outcome was moving from writing isolated Python exercises toward thinking about how concepts work together to solve a complete problem.

---

## Future Improvements

- Multiple Logic Labs with different topics
- Difficulty levels
- Randomized questions
- Progress tracking
- Graphical User Interface
- AI-powered conversational responses

---

## Project Status

Completed. Handles the full Logic Lab workflow including interaction, three logic questions, validation, score calculation, feedback, and exit handling.

---

**Decode Labs Internship | Project 1**
Built with Python by Malayika Tahir
