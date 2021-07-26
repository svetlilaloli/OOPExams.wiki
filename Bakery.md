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
## Task 2: Business Logic (150 points)
### The Controller Class
The business logic of the program should be concentrated around several commands. You are given interfaces, which you have to implement in the correct classes.

Note: The Controller class SHOULD NOT handle exceptions! The tests are designed to expect exceptions, not messages!
The first interface is IController. You must create a Controller class, which implements the interface and implements all of its methods. The constructor of Controller does not take any arguments. The given methods should have the logic described for each in the Commands section.

#### Data
There are several commands which control the business logic of the application. They are stated below. Also, the controller class holds all bakedFoods, drinks, and tables:
- bakedFoods – List of foods –  foods offered by the restaurant
- drinks – List of drinks – the drinks the restaurant offers
- tables – List of tables – all tables in the restaurant

The main functionality is represented by these public methods:
Also, 

NOTE: The Controller class should not handle any exceptions. That should be the responsibility of the class, which reads the commands and passes them to the Controller. 
#### Commands
There are several commands, which control the business logic of the application. They are stated below.

**AddFood Command**<br>
**Parameters**
- Type – string
- Name –  string
- Price – decimal

**Functionality**<br>
Creates food with the correct type. If the food is created successful, returns:<br>
"_Added {baked food name} ({baked food type}) to the menu_" 

**AddDrink Command**<br>
**Parameters**
- Type – string
- Name –  string
- Portion – int
- Brand - string

**Functionality**<br>
Creates a drink with the correct type. If the drink is created successful, returns:<br>
"_Added {drink name} ({drink brand}) to the drink menu_"

**AddTable Command**<br>
**Parameters**
- Type - string
- TableNumber – int
- Capacity - int

**Functionality**<br>
Creates a table with the correct type and returns:<br>
"_Added table number {table number} in the bakery_"

**ReserveTable Command**<br>
**Parameters**
- NumberOfPeople – int

**Functionality**<br>
Finds a table that is not reserved, and its capacity is enough for the number of people provided. If there are no such table returns:<br>
"_No available table for {numberOfPeople} people_"

In the other case reserves the table and returns:<br>
"_Table {table number} has been reserved for {numberOfPeople} people_"

**OrderFood Command**<br>
**Parameters**
- TableNumber - int
- FoodName - string

**Functionality**<br>
Finds the table with that number and the food with that name on the menu. If there are no such table returns:<br>
"_Could not find table {tableNumber}_"

If there are no such food returns:<br>
"_No {bakedFoodName} in the menu_"

In other case orders the food for that table and returns:<br>
"_Table {tableNumber} ordered {bakedFoodName}_"

**OrderDrink Command**<br>
**Parameters**
- TableNumber - int
- DrinkName – string
- DrinkBrand - string

**Functionality**<br>
Finds the table with that number and finds the drink with that name and brand. If there is no such table, it returns:<br>
"_Could not find table {tableNumber}_"

If there isn’t such drink, it returns:<br>
"_There is no {drinkName} {drinkBrand} available_"

In other case, it orders the drink for that table and returns:<br>
"_Table {tableNumber} ordered {drinkName} {drinkBrand}_"

**LeaveTable Command**<br>
**Parameters**
- TableNumber - int

**Functionality**<br>
Finds the table with the same table number. Gets the bill for that table and clears it. Finally returns:<br>
"_Table: {tableNumber}<br>
Bill: {table bill:f2}_"

**GetFreeTablesInfo Command**<br>
**Functionality**<br>
Finds all not reserved tables and for each table returns the table info.

**GetTotalIncome Command**<br>
Returns the total income for the restaurant for all orders.<br>
"_Total income: {income:f2}lv_"
### Input / Output
You are provided with one interface, which will help you with the correct execution process of your program. The interface is IEngine and the class implementing this interface should read the input and when the program finishes, this class should print the output.
You are given the Engine class with written logic in it. In order the code to be compiled, some parts are commented, don’t forget to comment them out. The try-catch block is also commented in order for the program to throw exceptions and for you to see them, comment it out when you are ready with this too.
### Input
Below, you can see the format in which each command will be given in the input:
- AddFood {type} {name} {price}
- AddDrink {type} {name} {Portion} {brand}
- AddTable {type} {tableNumber} {capacity}
- ReserveTable {numberOfPeople}
- OrderFood {tableNumber} {foodName}
- OrderDrink {tableNumber} {drinkName} {drinkBrand}
- LeaveTable {tableNumber}
- GetFreeTablesInfo
- GetTotalIncome
- END
### Output
Print the output from each command when issued. If an exception is thrown during any of the commands' execution, print the exception message.
### Examples
<table><tr><th>Input</th></tr>
<tr><td>AddFood Bread White 2.90<br>
AddDrink Water Spring 500 Divna<br>
AddTable InsideTable 1 10<br>
AddTable OutsideTable 2 20<br>
ReserveTable 5<br>
OrderFood 1 White<br>
OrderDrink 1 Spring Divna<br>
GetFreeTablesInfo<br>
LeaveTable 1<br>
GetTotalIncome<br>
END</td></tr>
<tr><th>Output</th></tr>
<tr><td>Added White (Bread) to the menu<br>
Added Spring (Divna) to the drink menu<br>
Added table number 1 in the bakery<br>
Added table number 2 in the bakery<br>
Table 1 has been reserved for 5 people<br>
Table 1 ordered White<br>
Table 1 ordered Spring Divna<br>
Table: 2<br>
Type: OutsideTable<br>
Capacity: 20<br>
Price per Person: 3.50<br>
Table: 1<br>
Bill: 16.90<br>
Total income: 16.90lv</td></tr>
<tr><th>Input</th></tr>
<tr><td>AddFood Bread Healthy 2.90<br>
AddFood Cake Choco 12.90<br>
AddDrink Water Spring -500 Divna<br>
AddDrink Tea HerbalTea 200 Bio<br>
AddTable InsideTable 1 10<br>
AddTable InsideTable 2 12<br>
AddTable InsideTable 3 11<br>
AddTable OutsideTable 4 20<br>
AddTable OutsideTable 5 -2<br>
AddTable OutsideTable 6 10<br>
ReserveTable 5<br>
ReserveTable 1<br>
ReserveTable 2<br>
OrderFood 1 Healthy<br>
OrderFood 2 Choco<br>
OrderFood 3 Choco<br>
OrderFood 4 Choco<br>
OrderDrink 1 Spring Divna<br>
OrderDrink 2 Spring Divna<br>
OrderDrink 2 Spring Herbal<br>
OrderDrink 3 Spring Monin<br>
GetFreeTablesInfo<br>
LeaveTable 1<br>
LeaveTable 2<br>
GetTotalIncome<br>
END</td></tr>
<tr><th>Output</th></tr>
<tr><td>Added Healthy (Bread) to the menu<br>
Added Choco (Cake) to the menu<br>
Portion cannot be less or equal to zero<br>
Added HerbalTea (Bio) to the drink menu<br>
Added table number 1 in the bakery<br>
Added table number 2 in the bakery<br>
Added table number 3 in the bakery<br>
Added table number 4 in the bakery<br>
Capacity has to be greater than 0<br>
Added table number 6 in the bakery<br>
Table 1 has been reserved for 5 people<br>
Table 2 has been reserved for 1 people<br>
Table 3 has been reserved for 2 people<br>
Table 1 ordered Healthy<br>
Table 2 ordered Choco<br>
Table 3 ordered Choco<br>
Table 4 ordered Choco<br>
There is no Spring Divna available<br>
There is no Spring Divna available<br>
There is no Spring Herbal available<br>
There is no Spring Monin available<br>
Table: 4<br>
Type: OutsideTable<br>
Capacity: 20<br>
Price per Person: 3.50<br>
Table: 6<br>
Type: OutsideTable<br>
Capacity: 10<br>
Price per Person: 3.50<br>
Table: 1<br>
Bill: 15.40<br>
Table: 2<br>
Bill: 15.40<br>
Total income: 30.80lv</td></tr></table>