# Easter Races
## Task 1: Structure (50 Points)
You are given 8 interfaces, and you have to implement their functionality in the correct classes.

It is not required to implement your structure with **Engine**, **CommandHandler**, **ConsoleReader**, **ConsoleWriter** etc. It's good practice but it's not required.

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
**void Add(T model)** - Adds an entity in the collection.

**bool Remove(T model)** - Removes an entity from the collection.

**T GetByName(string name)** - Returns an entity with that name.

**Collection<T> GetAll()** - Returns all entities (unmodifiable)
### Child Classes
Create **CarRepository**, **DriverRepository**, and **RaceRepository** repositories.
## Task 2: Business Logic (150 Points)
**The Controller Class**

The business logic of the program should be concentrated around several commands. You are given interfaces, which you have to implement in the correct classes.

Note: The ChampionshipController class SHOULD NOT handle exceptions! The tests are designed to expect exceptions, not messages!<br>
Note: The ChampionshipController class SHOULD HAVE an empty constructor!

The first interface is **IChampionshipController**. You must implement a **ChampionshipController** class, which implements the interface and implements all of its methods. The given methods should have the following logic:

**Commands**

There are several commands, which control the business logic of the application. They are stated below.
### CreateDriver Command
**Parameters**
- driverName - string

**Functionality**<br>
Creates a Driver with the given name and adds it to the appropriate repository.

The method should return the following message:<br>
"_Driver {name} is created._"

If a driver with the given name already exists in the driver repository, throw an ArgumentException with a message "_Driver {name} is already created._"
### CreateCar Command
**Parameters**
- type - string
- model - string
- horsePower - int

**Functionality**<br>
Create a Car with the provided model and horsepower and add it to the repository. There are two types of Car: "**Muscle**" and "**Sports**".

If the Car already exists in the appropriate repository throw an ArgumentException with the following message: "_Car {model} is already created._"

If the Car is successfully created, the method should return the following message: "_{"MuscleCar"/ "SportsCar"} {model} is created._"
### AddCarToDriver Command
**Parameters**
- driverName - String
- carModel - String

**Functionality**<br>
Gives the Car with a given name to the Driver with a given name (if exists).

If the Driver does not exist in the DriverRepository, throw InvalidOperationException with a message "__Driver {name} could not be found.__"

If the Car does not exist in the CarRepository, throw InvalidOperationException with a message "__Car {name} could not be found.__"

If everything is successful you should add the Car to the Driver and return the following message: "__Driver {driver name} received car {car name}.__"
### AddDriverToRace Command
**Parameters**
- raceName - string
- driverName - string

**Functionality**<br>
Adds a Driver to the Race.

If the Race does not exist in the RaceRepository, throw an InvalidOperationException with a message: "__Race {name} could not be found.__"

If the Driver does not exist in the DriverRepository, throw an InvalidOperationException with a message: "__Driver {name} could not be found.__"

If everything is successful, you should add the Driver to the Race and return the following message: "__Driver {driver name} added in {race name} race.__"
### CreateRace Command
**Parameters**
- name - string
- laps - int

**Functionality**<br>
Creates a Race with the given name and laps and adds it to the RaceRepository.

If the Race with the given name already exists, throw an InvalidOperationException with a message: "__Race {name} is already create.__"

If everything is successful you should return the following message: "__Race {name} is created.__"
### StartRace Command
**Parameters**<br>
- raceName - string

**Functionality**<br>
This method is the big deal. If everything is valid, you should arrange all Drivers and then return the three fastest Drivers. To do this you should sort all Drivers in descending order by the result of the CalculateRacePoints method in the Car object. In the end, if everything is valid remove this Race from the race repository.

If the Race does not exist in RaceRepository, throw an InvalidOperationException with a message: "__Race {name} could not be found.__"

If the participants in the race are less than 3, throw an InvalidOperationException with a message: "__Race {race name} cannot start with less than 3 participants.__"

If everything is successful, you should return the following message:<br>
"__Driver {first driver name} wins {race name} race.__"
"__Driver {second driver name} is second in {race name} race.__"
"__Driver {third driver name} is third in {race name} race.__"
### End Command
Exit the program.
## Input / Output
You are provided with one interface, which will help with the correct execution process of your program. The interface is IEngine and the class implementing this interface should read the input and when the program finishes, this class should print the output.
### Input
Below, you can see the format in which each command will be given in the input:
- CreateDriver {name}
- CreateCar {car type} {model} {horsepower}
- AddCarToDriver {driver name} {car name}
- AddDriverToRace {race name} {driver name}
- CreateRace {name} {laps}
- StartRace {race name}
- End
### Output
Print the output from each command when issued. If an exception is thrown during any of the commands' execution, print the exception message.
## Examples
<table><tr><th>Input</th/tr>
<tr><td>CreateDriver Michael<br>
CreateDriver Peter<br>
CreateCar Sports Porsche 380<br>
CreateCar Muscle Mustang 580<br>
CreateCar Muscle Corvette 440<br>
CreateRace Daytona 2<br>
AddCarToDriver Michael Porsche<br>
AddCarToDriver Peter Mustang<br>
AddCarToDriver Michael Corvette<br>
StartRace Daytona<br>
AddDriverToRace Daytona Michael<br>
AddDriverToRace Daytona Peter<br>
StartRace Daytona<br>
CreateDriver Brian<br>
AddDriverToRace Daytona Brian<br>
CreateCar Sports Mazda 350<br>
AddCarToDriver Brian Mazda<br>
AddDriverToRace Daytona Brian<br>
StartRace Daytona<br>
End</td><tr>

