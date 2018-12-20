[Script Link](https://github.com/RWahl005/FBLA-Game-Project/blob/master/Assets/Scripts/Questions/Question.cs)
## What is the Question Class?
The question class basically functions as a variable type. To make a Question you need to construct it using `new Question(...);`. The question is defined when you construct it. Nothing more is need to be done with making the question after you construct it.

## Constructing the Question Class.
Parameters:
```c#
Question(string question, List<string> answers, int correctAnswer);
```
> `string question`  
> The question that is being asked.  
  
> `List<string> answers`  
> A list containing the answers. (The game **always** expects 4 values in the list)  
  
> `int correctAnswer`  
> The correct answer in the list. (**Note:** In c# list values start at 0 and count up)  

## What is this class used for?
It is used to store the question in a neat and tidy way. Plus it is easy to call upon this class.

## Functions (Methods)
Layout:  
Visibility Type Name (Parameters)  
Description
```c#
public string getQuestion()
```
Grabs the question as a string.
```c#
public List<string> getAnswers()
```
Grabs the answers as a list.
```c#
public int getCorrectAnswer()
```
Grabs the correct answer.
# Developer Note:
### Do not directly edit the variable data of the question! (READ ONLY)
Instead use the clone function whenever wanting to grab the data and edit it. (For lists create a new list and just copy all of the data over into that new list. **Note: Do not set the new list equal to the function! Ex:`List<string> badExample = getAnswers();`**)
```c#
public object Clone()
```
Usage:
```c#
string question = getQuestion().Clone();
question = "It is now ok to edit this";
```