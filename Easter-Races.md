# Easter Races
## Task 1: Structure (50 Points)
You are given 8 interfaces, and you have to implement their functionality in the correct classes.

It is not required to implement your structure with **Engine**, **CommandHandler**, **ConsoleReader**, **ConsoleWriter**, and enc. It's good practice but it's not required.

There are **3** types of **entities** and **3** **repositories** in the application: **Car**, **Driver** and **Race**, and a Repository for each of them:
## Car
Car is a base class for any type of Car and it should not be able to be instantiated.
### Data
- Model - string
    - If the model is null, whitespace, or less than 4 symbols, throw an ArgumentException with a message "_Model {model} cannot be less than 4 symbols._"
    - All models are unique
- HorsePower - int
    - Every type of car has a different range of valid horsepower. If the horsepower is not in the valid range, throw an ArgumentException with a message "_Invalid horse power: {horsepower}._"
- CubicCentimeters - double 
    - Every type of car has different cubic centimeters.
### Behavior
**Double CalculateRacePoints(int Laps)**<br>
The CalculateRacePoints calculates the race points in the concrete Race with this formula:

cubic centimeters / horsepower * laps
### Constructor
A Car should take the following values upon initialization:
```c#
string model, int horsePower, double cubicCentimeters, int minHorsePower, int maxHorsePower
```
### Child Classes
There are several concrete types of Cars:

**MuscleCar**

The cubic centimeters for this type of car are 5000. The **minimum** horsepower is 400 and the **maximum** horsepower is 600.<br>
If you receive horsepower which is not in the given range throw ArgumentException with a message "_Invalid horse power: {horsepower}._".

**SportsCar**

The cubic centimeters for this type of car are 3000. The **minimum** horsepower is 250 and the **maximum** horsepower is 450.<br>
If you receive horsepower which is not in the given range throw ArgumentException with a message "_Invalid horse power: {horsepower}._".

## Driver
### Data
- Name - string
    - If the name is null, empty, or less than 5 symbols throw an ArgumentException with a message "_Name {name} cannot be less than 5 symbols._"
    - All names are unique
- Car - ICar
- NumberOfWins - int
- CanParticipate - bool 
    - Default behavior is false
    - Driver can participate in a race, ONLY if he has a Car (Car is not null)
### Behavior
**Void AddCar(Car Car)**

This method adds a Car to the Driver. If the car is null, throw ArgumentNullException with a message "_Car cannot be null._".<br>
If the given Car is not null, set the current Car as the given one and after that Driver can participate in a race.

**Void WinRace()**

When the Driver wins a Race, the number of wins should be increased.
### Constructor
A Driver should take the following values upon initialization:
```c#
string name
```
## Race
### Data
- Name - string
    - If the name is null, empty, or less than 5 symbols throw an ArgumentException with a message "_Name {name} cannot be less than 5 symbols._"
    - All names are unique
- Laps - int 
    - Throws ArgumentException with a message "_Laps cannot be less than 1._" if the laps are less than 1.
- Drivers - A collection of IDriver
### Behavior
**Void AddDriver(Driver Driver)**

This method adds a Driver to the Race if the Driver is valid. If the Driver is not valid, throw an Exception with the appropriate message.<br>
Exceptions are:
- If a Driver is a **null** throw an ArgumentNullException with the message "_Driver cannot be null._"
- If a Driver cannot participate in the Race (the Driver doesn't own a Car) throw an ArgumentException with the message "__Driver {driver name} could not participate in race.__"
- If the Driver already exists in the Race throw an ArgumentNullException with the message:
"_Driver {driver name} is already added in {race name} race._"
### Constructor
A Race should take the following values upon initialization:
```c#
string name, int laps
```
## Repository
The repository holds information about the entity.
### Data
- Models - A collection of T (entity)
### Behavior
**void Add(T model)**

Adds an entity in the collection.

**bool Remove(T model)**

Removes an entity from the collection.

**T GetByName(string name)**

Returns an entity with that name.

**Collection<T> GetAll()**

Returns all entities (unmodifiable)
### Child Classes
Create **CarRepository**, **DriverRepository**, and **RaceRepository** repositories.
