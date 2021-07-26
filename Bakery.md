# Bakery
## Overview
As we all love baked delicacies, today you were chosen to build a simple bakery software system. This system must have support for baked foods, tables, and drinks in the bakery. The project will consist of model classes and a controller class, which manages the interaction between the baked foods, drinks, and tables.
## Setup
- Upload only the Bakery project in every problem except Unit Tests
- Do not modify the interfaces or their namespaces
- Use strong cohesion and loose coupling
- Use inheritance and the provided interfaces wherever possible. 
- This includes constructors, method parameters, and return types
- Do not violate your interface implementations by adding more public methods or properties in the concrete class than the interface has defined
- Make sure you have no public fields anywhere
## Task 1: Structure (50 points)
For this task’s evaluation logic in the methods isn’t included.<br>
You are given interfaces, and you have to implement their functionality in the correct classes.
There are 3 types of entities in the application: **BakedFood**, **Drink**, **Table**.
### BakedFood
The **Food** is a base class for any type of food and it should **not** be able to be instantiated.
#### Data
- Name – string (If the name is null or whitespace throw an ArgumentException with a message "_Name cannot be null or white space!_")
- Portion – int (can’t be less or equal to 0. In these cases, throw an ArgumentException with a message "_Portion cannot be less or equal to zero_")
- Price – decimal (can’t be less or equal to 0. In these cases, throw an ArgumentException with a message "_Price cannot be less or equal to zero!_")

Once a baked food is initialized, it shouldn't be possible to change its properties' values.
#### Behavior
**string ToString()**<br>
Returns a string with information about each food. The returned string must be in the following format:<br>
"_{currentBakedFoodName}: {currentPortion}g - {currentPrice - formatted to the second digit}_"
#### Constructor
A food should take the following values upon initialization:
```C#
string name, int portion, decimal price
```
#### Child Classes
There are several concrete types of food:
- Bread – with constant value for InitialBreadPortion - 200
- Cake - with constant value for InitialCakePortion - 245
### Drink
The Drink is a base class for any type of drink and it should not be able to be instantiated.
#### Data
- Name – string (If the name is null or whitespace throw an ArgumenException with a message "_Name cannot be null or white space!_")
- Portion – int (if the portion is less than or equal to 0, throw an ArgumentException with a message "_Portion cannot be less or equal to zero_")
- Price – decimal (if the price is less than or equal to 0, throw an ArgumentException with a message "_Price cannot be less or equal to zero!_")
- Brand -  string (If the brand is null or whitespace thrown ArgumentException with a message "_Brand cannot be null or white space!_")

Once a drink is initialized, it shouldn't be possible to change its properties' values.
#### Behavior
**string ToString()**<br>
Returns a string with information about each drink. The returned string must be in the following format:<br>
"_{current drink name} {current brand name} - {current portion}ml - {current price - formatted to the second digit}lv_"
#### Constructor
A drink should take the following values upon initialization:
```C#
string name, int portion, decimal price, string brand
```
#### Child Classes
There are several concrete types of drink, which have different prices:
- Tea – with constant value for TeaPrice - 2.50
- Water – with constant value for WaterPrice - 1.50
### Table
The Table is a base class for different types of tables and should not be able to be instantiated.
#### Data
- FoodOrders – a collection of foods accessible only by the base class.
- DrinkOrders – a collection of drinks accessible only by the base class. 
- TableNumber – int the table number 
- Capacity – int the table capacity (capacity can’t be less than zero. In these cases, throw an ArgumentException with a message "_Capacity has to be greater than 0_")
- NumberOfPeople – int the count of people who want a table (number of people cannot be less or equal to 0. In these cases, throw an ArgumentException with a message "_Cannot place zero or less people!_")
- PricePerPerson – decimal the price per person for the table
- IsReserved – bool returns true if the table is reserved
- Price – calculated property, which calculates the price for all people
#### Constructor
A table should take the following values upon initialization:
```C#
int tableNumber, int capacity, decimal pricePerPerson
```
#### Child Classes
There are several concrete types of tables, which have different prices:
- InsideTable – with constant value for InitialPricePerPerson - 2.50
- OutsideTable – with constant value for InitialPricePerPerson - 3.50
#### Behavior
**void Reserve(int numberOfPeople)**<br>
Reserves the table with the count of people given.

**void OrderFood(IFood food)**<br>
Orders the provided food (think of a way to collect all the food which is ordered).

**void OrderDrink(IDrink drink)**<br>
Orders the provided drink (think of a way to collect all the drinks which are ordered).

**decimal GetBill()**<br>
Returns the bill for all of the ordered drinks and food.

**void Clear()**<br>
Removes all of the ordered drinks and food and finally frees the table and sets the count of people to 0.

**string GetFreeTableInfo()**<br>
Return a string with the following format:<br>
"_Table: {table number}<br>
Type: {table type}<br>
Capacity: {table capacity}<br>
Price per Person: {price per person for the current table}_"
