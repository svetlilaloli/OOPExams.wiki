# Task 1: Structure (50 points)
You are given 5 interfaces, and you have to implement their functionality in the correct classes.
There are 4 types of entities in the application: **Astronaut**, **Backpack**, **Mission**, **Planet**. There should also be an **AstronautRepository**, as well as **PlanetRepository**.
## Astronaut
Astronaut is a base class or any type of astronaut and it should not be able to be instantiated.
### Data
- Name – string 
    - If the name is null or whitespace, throw an ArgumentNullException with the message: "_Astronaut name cannot be null or empty._"
    - All names are unique
- Oxygen –  double
    - The oxygen of аn astronaut
    - If the oxygen is below 0, throw an ArgumentException with the message: "_Cannot create Astronaut with negative oxygen!_"
- CanBreath – calculated property, which returns a bool
- Bag – IBag
    - A property of type Backpack
### Behavior
#### virtual void Breath()
The Breath() method decreases astronauts' oxygen. Keep in mind that some types of **Astronaut** can implement the method in a different way. 
- The method decreases the astronauts' oxygen by 10 units.
- Astronaut's oxygen should not drop below zero
### Constructor
An Astronaut should take the following values upon initialization: 
```c#
string name, double oxygen
```
### Child Classes
There are several concrete types of Astronaut:
## Biologist
Has 70 initial units of oxygen.

The **Constructor** should take the following values upon initialization:
```c#
string name
```

**Behavior**

**void Breath()**

The breath method decreases the biologists' oxygen by 5 units.
## Geodesist
Has 50 initial units of oxygen.

The **Constructor** should take the following values upon initialization:
```c#
string name
```

## Meteorologist
Has initial 90 units of oxygen.

The **Constructor** should take the following values upon initialization:
```c#
string name
```
## Backpack
The Backpack is a class that holds a collection of items. It should be able to be instantiated.
### Data
- Items – a collection of strings
### Constructor
The constructor should not take any values upon initialization.
## Planet
The Planet is a class that holds information about the items that can be found on its surface. It should be able to be instantiated.
### Data
- Name – string
    - If the name is null or whitespace, throw an ArgumentNullException with the message: "_Invalid name!_"
- Items – a collection of strings
### Constructor
The constructor should take the following values upon initialization:
```c#
string name
```
## Mission
The Mission class holds the main action, which is the Explore method. 
### Behavior
**void Explore(IPlanet planet, ICollection<IAstronaut> astronauts)**

Here is how the Explore method works:
- The astronauts start going out in open space one by one. They can't go if they don't have any oxygen left.
- An astronaut lands on a planet and starts collecting its items one by one. 
- He finds an item and he takes a breath.
- He adds the item to his backpack and respectively the item must be removed from the planet.
- Astronauts can't keep collecting items if their oxygen becomes 0.
- If it becomes 0, the next astronaut starts exploring.
## AstronautRepository
The astronaut repository is a repository for the astronauts that are on the Space Station.
### Data
- Models – a collection of astronauts (unmodifiable)
### Behavior
**void Add(IAstronaut astronaut)**
- Adds an astronaut in the Space Station.
- Every astronaut is unique and it is guaranteed that there will not be an astronaut with the same name.

**bool Remove(IAstronaut astronaut)**
- Removes an astronaut from the collection. Returns true if the deletion was successful.

**IAstronaut FindByName(string name)**
- Returns an astronaut with that name if he exists. If he doesn't, returns null.
## PlanetRepository
The planet repository is a repository for planets that await to be explored.
### Data
- Models – a collection of planets (unmodifiable)
### Behavior
**void Add(IPlanet planet)**
- Adds a planet for exploration.
- Every planet is unique and it is guaranteed that there will not be a planet with the same name.

**bool Remove(IPlanet planet)**
- Removes a planet from the collection. Returns true if the deletion was successful.

**IPlanet FindByName(string name)**
- Returns a planet with that name. 
- It is guaranteed that the planet exists in the collection.
