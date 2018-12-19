# Main Game
## Get an instance of the script:
```c#
Camera.main.GetComponenet<MainGame>();
```

## Important Function
```c#
getCurrentQuestion();
```
> Returns ActiveQuestions

## Variables
> Name: questions  
> Type: List<Question>  
> Desc: Returns the questions list. (Do Not Edit this list in any way. Read Only)  
  
> Name: gq
> Type: GameQuestions

> Name: CurrentMode
> Type: GameMode
> Desc: Returns the current mode of the game. Question, Results, Game, or End.