# CarRacing
## Task 1: Structure (50 points)
You are given interfaces, and you have to implement their functionality in the correct classes.
There are 3 types of entities in the application: **Car**, **Racer**, **Map**. There should also be **CarRepository** and **RacerRepository**.
### Car
Car is a base class of any type of car and it should not be able to be instantiated.
#### Data
- Make – string
    - If the make is null or whitespace, throw an ArgumentException with the message: "_Car make cannot be null or empty._"
- Model – string  
    - If the model is null or whitespace, throw an ArgumentException with the message: "_Car model cannot be null or empty._"
- VIN – string
    - If the VIN is not exactly 17 characters long, throw an ArgumentException with the message: "_Car VIN must be exactly 17 characters long._"
    - All VINs will be unique
- HorsePower – int
    - If the horsepower is below 0, throw an ArgumentException with the message: "_Horse power cannot be below 0._"
- FuelAvailable – double
    - If the fuel available drops below 0, just set it to 0
- FuelConsumtpionPerRace – double
    - If the fuel consumption per race is below 0, throw an ArgumentException with message: "_Fuel consumption cannot be below 0._"
#### Behavior
**void Drive()**

The Drive() method should reduce the fuel available by the fuel consumption per race. Also when driving TunedCar reduces its horsepower by 3% every time because of engine wear.  Horsepower should be rounded to the closest integer number.

**Constructor**

A Car should take the following values upon initialization: 
```c#
string make, string model, string VIN, int horsePower, double fuelAvailable, double fuelConsumptionPerRace
```

**Child Classes**

There are two types of Car:
### SuperCar
The constructor should take 
```c#
string make, string model, string VIN, int horsePower
```
upon initialization.

SuperCar always starts with 80 liters of available fuel and 10 liters of fuel consumption per race.
### TunedCar
The constructor should take 
```c# 
string make, string model, string VIN, int horsePower
```
upon initialization.

TunedCar always starts with 65 liters of available fuel and 7.5 liters of fuel consumption per race.
### Racer
Racer is a base class for any type of racer and it should not be able to be instantiated.
#### Data
- Username - string 
    - If the username is null or whitespace, throw an ArgumentException with the message: "_Username cannot be null or empty._"
    - All usernames are unique
- RacingBehavior -  string
    - If the racing behavior is null or whitespace, throw an ArgumentException with the message: "_Racing behavior cannot be null or empty._"
- DrivingExperience -  int
    - If the driving experience is below 0 or over 100, throw an ArgumentException with the message: "_Racer driving experience must be between 0 and 100._"
- Car -  Car
    - If the car is null, throw an ArgumentException with the message: "_Car cannot be null or empty._"
#### Behavior
**void Race()**

When the Race() method is being called, the Racer's car is being driven. Also, every time Racer is racing, his driving experience is being increased depending on the racer type. ProfessionalRacer increases his driving experience with 10 every time he races and StreetRacer increases his driving experience with 5 every time he races. 

**bool IsAvailable()**

Returns if the Racer is available for a race. Racer is available for a race only if his Car has enough fuel available for completing a race.

**Constructor**

A Racer should take the following values upon initialization: 
```c#
string username, string racingBehavior, int drivingExperience, ICar car
```

**Child Classes**
There are two types of Racer:
### ProfessionalRacer
The constructor should take the following values upon initialization: 
```c#
string username, ICar car
```

ProfessionalRacer always starts with 30 driving experience and always has "strict" racing behavior.
### StreetRacer
The constructor should take the following values upon initialization:
```c#
string username, ICar car
```

StreetRacer always starts with 10 driving experience and always have "aggressive" racing behavior.
### Map
#### Behavior
**string StartRace(IRacer racerOne, IRacer racerTwo)**

This method calls the two players for a race. When a race is being completed, both racers should race. If one of the racers is not available for a race, the other one automatically wins the race. If both of the racers are not available for a race method returns a message saying that the race cannot be completed. When Racer races he drives his Car and gains driving experience. Also, this method should calculate which one of the racers is the winner. The Racer chance of winning the race depends on his car's horsepower, racer's driving experience, and racing behavior. The chance of winning a race is calculated by the car's horsepower multiplied by driving experience multiplied by racing behavior multiplier. If the racing behavior is "strict" the multiplier is 1.2 and if the racing behavior is "aggressive" the multiplier is 1.1. All in all the chance of winning the race is:
- chanceOfWinning = horsePower * drivingExperience * racingBehaviorMultiplier

Return a string that says which of the racers won:
- If both of the racers are not available:
    - "_Race cannot be completed because both racers are not available!_"
- If one of the racers is not available:
    - "_{winnerUsername} wins the race! {lostUsername} was not available to race!_" 
- If both racers are available and the race is completed:
    - "_{racerOneUsername} has just raced against {racerTwoUsername}! {winnerUsername} is the winner!_"

Note: There will not be a case where both racers have the same chance of winning the race!
### CarRepository
The car repository is a repository for all cars in the game.
#### Data
- Models - a collection of cars (unmodifiable)
#### Behavior
**void Add(ICar car)**
- If the car is null, throw an ArgumentException with the message: "_Cannot add null in Car Repository_".
- Adds a car to the collection.

**bool Remove(ICar car)**
- Removes a car from the collection. Returns true if the removal was successful, otherwise - false.

**ICar FindBy(string property)**
- Returns the car with the given VIN, if there is such a car. Otherwise, returns null.
### RacerRepository
The racer repository is a repository for all racers in the game.
#### Data
- Models - a collection of racers (unmodifiable)
#### Behavior
**void Add(IRacer racer)**
- If the racer is null, throw an ArgumentException with the message: "_Cannot add null in Racer Repository_".
- Adds a racer in the collection.

**bool Remove(IRacer racer)**
- Removes a racer from the collection. Returns true if the removal was successful, otherwise - false.

**IPlayer FindBy(string property)**
- Returns the first player with the given username if there is such player. Otherwise, returns null.