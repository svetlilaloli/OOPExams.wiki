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

**IRacer FindBy(string property)**
- Returns the first racer with the given username if there is such racer. Otherwise, returns null.
## Task 2: Business Logic (150 points)
## The Controller Class
The business logic of the program should be concentrated around several commands. You are given interfaces, which you have to implement in the correct classes.

Note: The Controller class SHOULD NOT handle exceptions! The tests are designed to expect exceptions, not messages!

The first interface is IController. You must create a **Controller** class, which implements the interface and all of its methods. The constructor of Controller does not take any arguments. The given methods should have the logic described for each in the Commands section.
### Data
You need to keep track of some things, this is why you need some private fields in your controller class:
- cars - CarRepository 
- racers – RacerRepository
- map - IMap
### Commands
There are several commands, which control the business logic of the application. They are stated below.

#### AddCar Command
**Parameters**
- type - string
- make - string
- model - string
- VIN - string
- horsePower - int

**Functionality**
Creates a **Car** and add it to the **CarRepository**. Valid types are: "**SuperCar**" and "**TunedCar**".

If the Car type is invalid, you have to throw an ArgumentException with the following message: "_Invalid car type!_"

If the Car is added successfully, the method should return the following string: "_Successfully added car {carMake} {carModel} ({VIN})._"
#### AddRacer Command
**Parameters**
- type - string
- username - string
- carVIN - string

**Functionality**

Creates a **Racer** of the given type and adds it to the **RacerRepository**. Valid types are: "**ProfessionalRacer**" and "**StreetRacer**". 

If the car is not found throw ArgumentException with the message: "_Car cannot be found!_"

If the racer type is invalid, throw an ArgumentException with the message: "_Invalid racer type!_"

The method should return the following string if the operation is successful: "_Successfully added racer {racerUsername}._"
#### BeginRace Command
**Parameters**
- racerOneUsername - string
- racerTwoUsername - string

**Functionality**

Finds both Racers and they start racing.  It returns the result from **StartRace()** method.

If one of the racers cannot be found throw ArgumentException with the message: "_Racer {racerUsername} cannot be found!_"
#### Report Command
**Functionality**

Returns information about each racer separated with a new line. Order them by driving experience descending, then by username alphabetically. You can use the overridden ToString() Racer method.

"_{racer type}: {racer username}_"<br>
"_--Driving behavior: {racingBehavior}_"<br>
"_--Driving experience: {drivingExperience}_"<br>
"_--Car: {carMake} {carModel} ({carVIN})_"

Note: Use \r\n or Environment.NewLine for a new line and don't forget to trim the end if you use StringBuilder.
#### Exit Command
**Functionality**

Ends the program.
## Input / Output
You are provided with one interface, which will help you with the correct execution process of your program. The interface is IEngine and the class implementing this interface should read the input and when the program finishes, this class should print the output.
You are given the Engine class with written logic in it. In order for the code to be compiled, some parts are commented, don't forget to uncomment them. The try-catch block is also commented in order for the program to throw exceptions and for you to see them, uncomment it when you are ready with this too.
### Input
Below, you can see the format in which each command will be given in the input:
- AddCar {type} {make} {model} {VIN} {horsePower}
- AddRacer {type} {username} {carVIN}
- BeginRace {racerOneUsername} {racerTwoUsername}
- Report
- Exit
### Output
Print the output from each command when issued. If an exception is thrown during any of the commands' execution, print the exception message.
### Examples
<table><tr><th>Input</th></tr>
<tr><td>AddCar SuperCar BMW M8 JN1HJ01P0MT518872 617<br>
AddCar SuperCar Audi RS6 5N1AN08W86C526409 591<br>
AddCar SuperCar Mercedes-Benz GT-R 3FAFP31382R13420 585<br>
AddCar MuscleCar Ford Mustang 2FMDK36C67BB54960 670<br>
AddCar TunedCar BMW 325ci-E46 KNAFE161585017020 630<br>
AddCar TunedCar Audi A4-B5 WBSDE93413CF93422 330<br>
AddCar TunedCar Toyota Supra 1C6RD6GT7CS324125 810<br>
AddCar SuperCar BMW M5-Competition 4S2CK58E5S4358652 625<br>
AddCar TunedCar BMW 328i-E36 4S2CK58W0Y4300188 430<br>
AddRacer ProfessionalRacer Shopoff 5N1AN08W86C526409<br>
AddRacer StreetRacer Kris KNAFE161585017020<br>
AddRacer ProfessionalRacer Atanas JN1HJ01P0MT518872<br>
AddRacer ImaginaryRacer Pesho WBSDE93413CF93422<br>
AddRacer StreetRacer Dancho 4S2CK58W0Y4300188<br>
AddRacer StreetRacer Gosho 1G2ZH158664178053<br>
BeginRace Kris Dancho<br>
BeginRace Gosho Kris<br>
BeginRace Kris Pesho<br>
BeginRace Pesho Gosho<br>
Report<br>
Exit</td></tr>
<tr><th>Output</th></tr>
<tr><td>Successfully added car BMW M8 (JN1HJ01P0MT518872).<br>
Successfully added car Audi RS6 (5N1AN08W86C526409).<br>
Car VIN must be exactly 17 characters long.<br>
Invalid car type.<br>
Successfully added car BMW 325ci-E46 (KNAFE161585017020).<br>
Successfully added car Audi A4-B5 (WBSDE93413CF93422).<br>
Successfully added car Toyota Supra (1C6RD6GT7CS324125).<br>
Successfully added car BMW M5-Competition (4S2CK58E5S4358652).<br>
Successfully added car BMW 328i-E36 (4S2CK58W0Y4300188).<br>
Successfully added racer Shopoff.<br>
Successfully added racer Kris.<br>
Successfully added racer Atanas.<br>
Invalid racer type!<br>
Successfully added racer Dancho.<br>
Car cannot be found!<br>
Kris has just raced against Dancho! Kris is the winner!<br>
Racer Gosho cannot be found!<br>
Racer Pesho cannot be found!<br>
Racer Pesho cannot be found!<br>
ProfessionalRacer: Atanas<br>
--Driving behavior: strict<br>
--Driving experience: 30<br>
--Car: BMW M8 (JN1HJ01P0MT518872)<br>
ProfessionalRacer: Shopoff<br>
--Driving behavior: strict<br>
--Driving experience: 30<br>
--Car: Audi RS6 (5N1AN08W86C526409)<br>
StreetRacer: Dancho<br>
--Driving behavior: aggressive<br>
--Driving experience: 15<br>
--Car: BMW 328i-E36 (4S2CK58W0Y4300188)<br>
StreetRacer: Kris<br>
--Driving behavior: aggressive<br>
--Driving experience: 15<br>
--Car: BMW 325ci-E46 (KNAFE161585017020)</td></tr>
<tr><th>Input</th></tr>
<tr><td>AddCar SuperCar BMW M8 JN1HJ01P0MT518872 617<br>
AddCar TunedCar BMW 328i-E36 4S2CK58W0Y4300188 430<br>
AddCar SuperCar Audi RS6 5N1AN08W86C526409 591<br>
AddCar TunedCar BMW 325ci-E46 KNAFE161585017020 630<br>
AddCar TunedCar Audi A4-B5 WBSDE93413CF93422 330<br>
AddCar TunedCar Toyota Supra 1C6RD6GT7CS324125 810<br>
AddRacer ProfessionalRacer Shopoff 5N1AN08W86C526409<br>
AddRacer StreetRacer Kris KNAFE161585017020<br>
AddRacer ProfessionalRacer Atanas JN1HJ01P0MT518872<br>
AddRacer StreetRacer Dancho 4S2CK58W0Y4300188<br>
BeginRace Dancho Shopoff<br>
BeginRace Dancho Atanas<br>
BeginRace Dancho Kris<br>
BeginRace Atanas Dancho<br>
BeginRace Shopoff Atanas<br>
BeginRace Shopoff Dancho<br>
BeginRace Kris Atanas<br>
BeginRace Kris Dancho<br>
BeginRace Dancho Kris<br>
BeginRace Dancho Shopoff<br>
BeginRace Dancho Kris<br>
BeginRace Kris Atanas<br>
BeginRace Kris Shopoff<br>
BeginRace Atanas Kris<br>
BeginRace Shopoff Kris<br>
BeginRace Kris Atanas<br>
BeginRace Kris Dancho<br>
Report<br>
Exit</td></tr>
<tr><th>Output</th></tr>
<tr><td>Successfully added car BMW M8 (JN1HJ01P0MT518872).<br>
Successfully added car BMW 328i-E36 (4S2CK58W0Y4300188).<br>
Successfully added car Audi RS6 (5N1AN08W86C526409).<br>
Successfully added car BMW 325ci-E46 (KNAFE161585017020).<br>
Successfully added car Audi A4-B5 (WBSDE93413CF93422).<br>
Successfully added car Toyota Supra (1C6RD6GT7CS324125).<br>
Successfully added racer Shopoff.<br>
Successfully added racer Kris.<br>
Successfully added racer Atanas.<br>
Successfully added racer Dancho.<br>
Dancho has just raced against Shopoff! Shopoff is the winner!<br>
Dancho has just raced against Atanas! Atanas is the winner!<br>
Dancho has just raced against Kris! Dancho is the winner!<br>
Atanas has just raced against Dancho! Atanas is the winner!<br>
Shopoff has just raced against Atanas! Atanas is the winner!<br>
Shopoff has just raced against Dancho! Shopoff is the winner!<br>
Kris has just raced against Atanas! Atanas is the winner!<br>
Kris has just raced against Dancho! Dancho is the winner!<br>
Dancho has just raced against Kris! Kris is the winner!<br>
Dancho has just raced against Shopoff! Shopoff is the winner!<br>
Kris wins the race! Dancho was not available to race!<br>
Kris has just raced against Atanas! Atanas is the winner!<br>
Kris has just raced against Shopoff! Shopoff is the winner!<br>
Atanas has just raced against Kris! Atanas is the winner!<br>
Shopoff has just raced against Kris! Shopoff is the winner!<br>
Atanas wins the race! Kris was not available to race!<br>
Race cannot be completed because both racers are not available!<br>
ProfessionalRacer: Atanas<br>
--Driving behavior: strict<br>
--Driving experience: 90<br>
--Car: BMW M8 (JN1HJ01P0MT518872)<br>
ProfessionalRacer: Shopoff<br>
--Driving behavior: strict<br>
--Driving experience: 90<br>
--Car: Audi RS6 (5N1AN08W86C526409)<br>
StreetRacer: Dancho<br>
--Driving behavior: aggressive<br>
--Driving experience: 50<br>
--Car: BMW 328i-E36 (4S2CK58W0Y4300188)<br>
StreetRacer: Kris<br>
--Driving behavior: aggressive<br>
--Driving experience: 50<br>
--Car: BMW 325ci-E46 (KNAFE161585017020)</td></tr></table>