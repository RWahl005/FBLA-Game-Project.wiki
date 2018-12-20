## What is it?
This is the class that stores all of the [ActiveQuestions](https://github.com/RWahl005/FBLA-Game-Project/blob/master/Assets/Scripts/Questions/ActiveQuestions.cs) for the game. This class is **always** referenced from the main class.

## Constructing it
**This class is to be only constructed once by the MainGame class.**  
For reference purposes here is how to construct it.
```c#
new GameQuestions(List<Question> ques);
```

## Methods
```c#
public List<ActiveQuestions> getActiveQuestions();
```
Return all of the active questions being used by the game.