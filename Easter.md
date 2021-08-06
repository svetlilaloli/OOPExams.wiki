# Task 1: Structure (50 points)
For this task’s evaluation logic in the methods isn’t included.<br>
You are given interfaces, and you have to implement their functionality in the correct classes.

There are 4 types of entities in the application: **Bunny**, **Egg**, **Workshop**, and **Dye**. There should also be **BunnyRepository** and **EggRepository**.
## Bunny
Bunny is a base class of any type of bunny and it should not be able to be instantiated.
### Data
- Name - string
    - If the name is null or whitespace, throw an ArgumentException with the message: "_Bunny name cannot be null or empty._"
    - All names will be unique
- Energy - int
    - The energy of a bunny
    - If a Bunny’s energy drops below 0, set it to 0
- Dyes - ICollection<IDye>
    - A collection of a bunny's dyes
### Constructor
A Bunny should take the following values upon initialization:
```c#
string name, int energy
```
### Behavior
**abstract void Work()**

The Work() method decreases the bunny's energy by 10. 
- If a Bunny’s energy drops below 0, set it to 0.

**void AddDye(IDye Dye)**

This method adds the given Dye to the Bunny's collection of Dyes. 
### Child Classes
There are several concrete types of Bunny:

#### HappyBunny
Has 100 initial energy.<br>
A HappyBunny should take the following values upon initialization: 
```c#
string name
```
#### SleepyBunny
Has 50 initial energy.<br>
A SleepyBunny should take the following values upon initialization: 
```c#
string name
```
##### Behavior
The **method Work()** decreases the Bunny's energy by additional 5 units (15 in total).
## Dye
The Dye is a class that represents the tool, which a Bunny uses to color Egg. 
### Data
- Power - int 
    - The power of an Dye
    - If the power is below 0, set it to 0.
### Constructor
An Dye should take the following values upon initialization: 
```c#
int power
```
### Behavior
**void Use()**

The Use() method decreases the Dye's power by 10. 
- An Dye's power should not drop below 0, if the power becomes less than 0, set it to 0

**bool IsFinished()**
- This method returns true if the power is equal to 0
## Egg
This is the class that holds information about the Egg that a Bunny is working on. 
### Data
- Name - string
    - The name of an Egg
    - If the name is null or whitespace, throw an ArgumentException with the message: "_Egg name cannot be null or empty._"
- EnergyRequired - int
    - The energy an egg requires in order to be colored
    - If the energyRequired is below 0, set it to 0
### Constructor
An Egg should take the following values upon initialization: 
```c#
string name, int energyRequired
```
### Behavior
**void GetColored()**

The GetColored() method decreases the required energy of the egg by 10 units.
- An egg's required energy should not drop below 0.

**bool IsDone()**

The IsDone() method returns true if the energyRequired is equal to 0.

## Workshop
The Workshop class holds the main action, which is the Color method.
### Constructor
A Workshop should take no values upon initialization.
### Behavior
**void Color(IEgg Egg, IBunny Bunny)**

Here is how the Color method works:
- The bunny starts coloring the egg. This is only possible if the bunny has energy and a dye that isn't finished.
- At the same time the egg is getting colored, so call the GetColored() method for the egg. 
- Keep working until the egg is done or the bunny has energy and dyes to use.
- If at some point the power of the current dye reaches or drops below 0, meaning it is finished, then the Bunny should take the next Dye from its collection if it has any left.

## BunnyRepository
The Bunny repository is a repository for the bunnies working for you.
### Data
- Models - a collection of bunnies (unmodifiable)
### Behavior
**void Add(IBunny Bunny)**
- Adds a bunny to the collection.
- Every bunny is unique and it is guaranteed that there will not be a Bunny with the same name

**bool Remove(IBunny Bunny)**
- Removes a bunny from the collection. Returns true if the deletion was successful, otherwise - false.

**IBunny FindByName(string name)**
- Returns the first bunny with the given name if such exists. Otherwise, returns null.
## EggRepository
The Egg repository is a repository for eggs that await to be colored.
### Data
- Models - a collection of Eggs (unmodifiable)
### Behavior
**void Add(IEgg Egg)**
- Adds an egg to the collection.
- Every egg is unique and it is guaranteed that there will not be an egg with the same name

**bool Remove(IEgg Egg)**
- Removes an egg from the collection. Returns true if the deletion was successful, otherwise - false.

**IEgg FindByName(string name)**
- Returns the first egg with the given name if such exists. Otherwise, returns null.