## Going to the correct file.
The script that controls the game is the MainGame script. In the MainGame script go to the function:
```c#
private void addQuestions()
{
//...
}
```

## Adding a question
You want to add a question to the questions list.
```c#
questions.add(new Question(...));
```
The Question Constructor takes the following parameters:
```c#
string question, List<string> answers, int correctAnswer
```
## Parameter descriptions
> string question  
> Type: String  
> desc: the question   
> example: "How are you?"
  
> `List<string> answers`  
> Type: `List<string>`  
> desc: The answers  
> example: `new List<string> { "Good", "Bad", "Who know.", "Stop Asking"}`  
  
> int correctAnswer  
> Type: int  
> desc: The correct number correlating to the list. (Starts at 0). For example if "Good" was the correct answer then the value would be 0. If it was Stop Asking then the value would be 3.  
> example: 0 
## Overall Examples  
```c#
private void addQuestions()
    {
        questions.Add(new Question("What is green?", new List<string> { "Red", "Blue", "Green", "IDK"}, 2));
        questions.Add(new Question("Who am I?", new List<string> { "No One", "Who Cares?", "Hungry", "o" }, 1));
        questions.Add(new Question("Example Question 1", new List<string> { "Answer A", "Answer B", "Answer C", "Answer D" }, 3));
    }
``` 