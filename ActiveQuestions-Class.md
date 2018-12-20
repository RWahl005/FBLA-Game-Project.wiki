## What is it?
This is the question class generated for use in the game. The computer automatically generates these questions when the game starts. The answers are automatically randomized (The correct answer value is also automatically updated).

## Constructor
Constructing this class is rare since the game does it on startup.
```c#
new ActiveQuestions(Question baseQuestion);
```

## Methods
```c#
public Question getBaseQuestion();
```
Returns the base question.
```c#
public List<String> getAnswers();
```
Returns the answers (Automatically randomized.)
```c#
public int getCorrectAnswer();
```
Returns the correct answer (Automatically Updated)