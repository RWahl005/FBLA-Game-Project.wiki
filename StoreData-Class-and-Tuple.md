**This entire page is Deprecated. Tuple no longer has a current use within the code however is free to use for any purpose you need it for.**

The Tuple script is a way to store 3 variables in one. It is used to save the game data.

## Usage
```c#
Tuple<var1, var2, var>
```

## Grabbing data from it.
To get the data use `.item1` for var1, `.item2` for var2, and `.item3` for var3.  

# Store Data Class
## Storing Data.
# Old Documentation (Deprecated methods)
### Methods
```c#
addQuestion(ActiveQuestions question, int answer);
```
> Parameters: ActiveQuestions question, int answer  
> Desc: Add questions to the save data  
```c#
getLatestQuestion();
```
> Returns Tuple<DataUser, ActiveQuestions, int>
> Grabs the most recent questions data.