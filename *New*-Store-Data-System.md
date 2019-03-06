## Getting Data in the game.
### Getting the instance of the StoreData class.
#### In the Game Scene:
Grab it off of the main camera.
```c#
StoreData sd = Camera.main.getComponent<StoreData>();
```
#### In the Results Scene:
Access the DataStore class.
```c#
StoreData sd = DataStore.sd;
```
### Getting a DataPlayer
First get the round you want to get the results for.
```c#
DataRound dr = sd.getLatestRound();
```
Then get the player or ai car.
```c#
DataPlayer dps = dr.getDataPlayerByUser(DataUser);
// In this example I will use the player.
Data Player dps = dr.getDataPlayerByUser(DataUser.Player);
```
## Storing Data in the game.
### How to store the data.
First grab the StoreData class from the main camera.
```c#
StoreData sd = Camera.main.getComponent<StoreData>();
```
Then add a round using the addRound method.
```c#
sd.addRound(new DataRound(...));
```
### Creating the data round
To create the data round you must first construct it.
```c#
new DataRound();
```
The constructor takes the following parameters:
```c#
ActiveQuestions aq, List<DataPlayer> dp
```
Let's say we have a list of DataPlayer named dp and the ActiveQuestions named aq.  
It would look like this:
```c#
sd.addround(new DataRound(aq, dp));
```
### Creating the DataPlayer
To create a DataPlayer you must first construct it.
```c#
new DataPlayer();
```
The constructor takes the following parameters: 
```c#
DataUser du, float time, int position, int answer
```