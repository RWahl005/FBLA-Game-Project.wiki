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
```
string question, List<string> 
```