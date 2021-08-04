# Task 1: Structure (50 points)
For this task’s evaluation logic in the methods isn’t included.

You are given interfaces, and you have to implement their functionality in the correct classes.
There are 3 types of entities in the application: **Aquarium**, **Fish**, **Decoration**. There should also be **DecorationRepository**.

## Decoration
**Decoration** is a base class of any type of decoration and it should not be able to be instantiated.
### Data
- Comfort - int 
- Price - decimal
    - The price of the decoration
### Constructor
A Decoration should take the following values upon initialization: 
```c#
int comfort, decimal price
```
### Child Classes
There are several concrete types of Decoration:

**Ornament**

Has 1 comfort and its price is 5.

**Constructor** should take no values upon initialization.

**Plant**

Has 5 comfort and its price is 10.

**Constructor** should take no values upon initialization.

## Fish
Fish is a base class of any type of fish and it should not be able to be instantiated.
### Data
- Name - string 
    - If the name is null or whitespace, throw an ArgumentException with the message: "_Fish name cannot be null or empty._"
    - All names are unique
- Species -  string
    - If the species is null or whitespace, throw an ArgumentException with the message: "_Fish species cannot be null or empty._"
- Size -  int
    - The size of the Fish
- Price - decimal
    - The price of the Fish
    - If the price is below or equal to 0, throw an ArgumentException with the message: "_Fish price cannot be below or equal to 0._"
### Behavior
**abstract void Eat()**

The Eat() method increases the Fish’s size.
### Constructor
A Fish should take the following values upon initialization: 
```c#
string name, string species, decimal price
```
### Child Classes
There are several concrete types of Fish:

**FreshwaterFish**

Has 3 initial size.

Can only live in FreshwaterAquarium!

**Constructor** should take the following values upon initialization:
```c#
string name, string species, decimal price
```
**Behavior**

**void Eat()**
- The method increases the fish’s size by 3.

**SaltwaterFish**

Has 5 initial size.

Can only live in SaltwaterAquarium!

**Constructor** should take the following values upon initialization:
```c#
string name, string species, decimal price
```

**Behavior**

**void Eat()**
- The method increases the fish’s size by 2.

## Aquarium
Aquarium is a base class of any type of Aquarium and it should not be able to be instantiated.
### Data
- Name - string 
    - If the name is null or whitespace, throw an ArgumentException with the message: "_Aquarium name cannot be null or empty._"
    - All names are unique
- Capacity -  int
    - The number of Fish аn Aquarium can have
- Decorations - ICollection<IDecoration>
- Fish - ICollection<IFish>
- Comfort - calculated property, which returns an int
    - How is it calculated: The sum of each decoration’s comfort in the Aquarium
### Behavior
**void AddFish(IFish fish)**

Adds a Fish in the Aquarium if there is a capacity for it, otherwise, throw an InvalidOperationException with message "Not enough capacity.";

**bool RemoveFish(IFish fish)**

Removes a Fish from the Aquarium. Returns true if the Fish is removed successfully, otherwise - false.

**void AddDecoration(IDecoration decoration)**

Adds a Decoration in the Aquarium.

**void Feed()**

The Feed() method feeds all fish, calls their Eat() method.

**string GetInfo()**

Returns a string with information about the Aquarium in the format below. If the Aquarium doesn't have fish, print "none" instead.
"_{aquariumName} ({aquariumType}):_
_Fish: {fishName1}, {fishName2}, {fishName3} (…) / none_
_Decorations: {decorationsCount}_
_Comfort: {aquariumComfort}_"

### Constructor
An Aquarium should take the following values upon initialization: 
```c#
string name, int capacity
```
### Child Classes
There are 2 concrete types of Aquarium:

**FreshwaterAquarium**

Has 50 capacity.

**Constructor** should take the following values upon initialization:
```c#
string name
```

**SaltwaterAquarium**

Has 25 capacity

**Constructor** should take the following values upon initialization:
```c#
string name
```

## DecorationRepository
The decoration repository is a repository for the decorations that are in the AquaShop.
### Data
- Models - a collection of decorations (unmodifiable)
### Behavior
**void Add(IDecoration decoration)**
- Adds a decoration to the collection.

**bool Remove(IDecoration decoration)**
- Removes a decoration from the collection. Returns true if the deletion was successful, otherwise - false.

**IDecoration FindByType(string type)**
- Returns the first decoration of the given type if there is. Otherwise, returns null.
