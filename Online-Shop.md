# Online Shop
## Task 1: Structure (50 Points)
For this task's evaluation, logic, in the methods, isn't included.<br>
You are given interfaces and you have to implement their functionality in the correct classes.<br>
There are 4 types of entities in the application: **Product**, **Component**, **Peripheral**, **Computer**.
### Product
The **Product** is a base class for **components**, **peripherals**, and **computers** and it should not be able to be instantiated.
#### Data
- Id – int (cannot be less than or equal to 0. In that case, throw ArgumentException with a message "_Id can not be less or equal than 0._")
- Manufacturer – string (cannot be null or whitespace. In that case, throw ArgumentException with a message "_Manufacturer can not be empty._")
- Model – string (cannot be null or whitespace. In that case, throw ArgumentException with a message "_Model can not be empty._")
- Price – decimal (cannot be less than or equal to 0. In that case, throw ArgumentException with a message "_Price can not be less or equal than 0._")
- OverallPerformance – double (cannot be less than or equal to 0. In that case, throw ArgumentException with a message "_Overall Performance can not be less or equal than 0._")
#### Constructor
A product should take the following values upon initialization:
```c#
int id, string manufacturer, string model, decimal price, double overallPerformance
```
#### Override ToString() method:

"Overall Performance: {overall performance}. Price: {price} - {product type}: {manufacturer} {model} (Id: {id})"
#### Child Classes
There are several concrete types of products:
- Component
- Peripheral
- Computer
### Component
The Component is a derived class from Product and a base class for any components and it should not be able to be instantiated.
#### Data
- Generation – int
#### Constructor
A product should take the following values upon initialization:
```c#
int id, string manufacturer, string model, decimal price, double overallPerformance, int generation
```
#### Override ToString() method:
"Overall Performance: {overall performance}. Price: {price} - {product type}: {manufacturer} {model} (Id: {id}) Generation: {generation}"
#### Child Classes
There are several specific types of components, where the overall performance has a different multiplier:
- CentralProcessingUnit - multiplier is 1.25
- Motherboard – multiplier is 1.25
- PowerSupply – multiplier is 1.05
- RandomAccessMemory – multiplier is 1.20
- SolidStateDrive – multiplier is 1.20
- VideoCard – multiplier is 1.15

Example: If we create the CentralProcessingUnit with overallPerformance – 50, from the constructor, and multiplier 1.25, the overallPerformance should be 62.50.
### Peripheral
The Peripheral is a derived class from Product and a base class for any peripherals and it should not be able to be instantiated.
#### Data
- ConnectionType – string
#### Constructor
A product should take the following values upon initialization:
```c#
int id, string manufacturer, string model, decimal price, double overallPerformance, string connectionType
```
#### Override ToString() method:
"Overall Performance: {overall performance}. Price: {price} - {product type}: {manufacturer} {model} (Id: {id}) Connection Type: {connection type}"
#### Child Classes
There are several concrete types of peripherals:
- Headset
- Keyboard
- Monitor
- Mouse
### Computer
The Computer is a derived class from Product and a base class for any computers and it should not be able to be instantiated.
#### Data
- Components – IReadOnlyCollection
- Peripherals – IReadOnlyCollection
- OverallPerformance – override the base functionality (if the components collection is empty, it should return only the computer overall performance, otherwise return the sum of the computer overall performance and the average overall performance from all components)
- Price – override the base functionality (The price is equal to the total sum of the computer price with the sum of all component prices and the sum of all peripheral prices)
#### Constructor
A product should take the following values upon initialization:
```c#
int id, string manufacturer, string model, decimal price, double overallPerformance
```
#### Override ToString() method:
"Overall Performance: {overall performance}. Price: {price} - {product type}: {manufacturer} {model} (Id: {id})"<br>
" Components ({components count}):"<br>
"  {component one}"<br>
"  {component two}"<br>
"  {component n}"<br>
" Peripherals ({peripherals count}); Average Overall Performance ({average overall performance peripherals}):"<br>
"  {peripheral one}"<br>
"  {peripheral two}"<br>
"  {peripheral n}"

Note: Be careful, some of the rows have one or two whitespaces at the beginning of the sentences!
#### Behavior
**void AddComponent(IComponent component)**<br>
If the components collection contains a component with the same component type, throw an ArgumentException with the message "_Component {component type} already exists in {computer type} with Id {id}._"<br>
Otherwise, add the component to the components collection.<br>

**IComponent RemoveComponent(string componentType)**<br>
If the components collection is empty or does not have a component of that type, throw an ArgumentException with the message "_Component {component type} does not exist in {computer type} with Id {id}._"<br>
Otherwise, remove the component of that type and return it.<br>

**void AddPeripheral(IPeripheral peripheral)**<br>
If the peripherals collection contains a peripheral with the same peripheral type, throw an ArgumentException with the message "_Peripheral {peripheral type} already exists in {computer type} with Id {id}._"<br>
Otherwise, add the peripheral to peripherals collection.<br>

**IPeripheral RemovePeripheral(string peripheralType)**<br>
If the peripherals collection is empty or does not have a peripheral of that type, throw an ArgumentException with the message "_Peripheral {peripheral type} does not exist in {computer type} with Id {id}._"<br>
Otherwise remove the peripheral of that type and return it.
#### Child Classes
There are several specific types of computers, where the overall performance has a different value:
- DesktopComputer – overall performance is 15
- Laptop – overall performance is 10

Child classes should not receive an overall performance as a parameter from the constructor.
## Task 2: Business Logic (150 Points)
### The Controller Class
The business logic of the program should be concentrated around several commands. You are given interfaces, which you have to implement in the correct classes.<br>
Note: The Controller class SHOULD NOT handle exceptions! The tests are designed to expect exceptions, not messages!
The first interface is the IController. You must create a Controller class, which implements the interface and implements all of its methods. The constructor, of the Controller, does not take any arguments. The given methods should have the logic, described for each in the Commands section.
#### Commands
There are several commands, which control the business logic of the application. They are stated below.<br> 
NOTE: For each command, except for "**AddComputer**" and "**BuyBest**", you must check if a computer, with that id, exists in the computers collection. If it doesn't, throw an ArgumentException with the message "_Computer with this id does not exist._".

##### **AddComputer** Command

**Parameters**
- computerType – string
- id – int
- manufacturer – string
- model – string
- price – decimal

**Functionality**<br>
Creates a computer with the correct type and adds it to the collection of computers.
If a computer, with the same id, already exists in the computers collection, throw an ArgumentException with the message "Computer with this id already exists."
If the computer type is invalid, throw an ArgumentException with the message "Computer type is invalid."
If it's successful, returns "Computer with id {id} added successfully.".
##### **AddComponent** Command
**Parameters**
- computerId – int
- id – int
- componentType – string
- manufacturer – string
- model – string
- price – decimal
- overallPerformance – double
- generation – int

**Functionality**<br>
Creates a component with the correct type and adds it to the computer with that id, then adds it to the collection of components in the controller.
If a component, with the same id, already exists in the components collection, throws an ArgumentException with the message "_Component with this id already exists._"<br>
If the component type is invalid, throws an ArgumentException with the message "_Component type is invalid._"
If it's successful, returns "Component {component type} with id {component id} added successfully in computer with id {computer id}.".
 
##### **RemoveComponent** Command
**Parameters**
- componentType – string
- computerId – int

**Functionality**<br>
Removes a component, with the given type from the computer with that id, then removes component from the collection of components.
If it's successful, it returns "Successfully removed {component type} with id {component id}.".
##### **AddPeripheral** Command
**Parameters**
- computerId – int
- id – int
- peripheralType – string
- manufacturer – string
- model – string
- price – decimal
- overallPerformance – double
- connectionType – string

**Functionality**<br>
Creates a peripheral, with the correct type, and adds it to the computer with that id, then adds it to the collection of peripherals in the controller.
If a peripheral, with the same id, already exists in the peripherals collection, it throws an ArgumentException with the message "_Peripheral with this id already exists._"<br>
If the peripheral type is invalid, throws an ArgumentException with the message "_Peripheral type is invalid._"<br>
If it's successful, it returns "Peripheral {peripheral type} with id {peripheral id} added successfully in computer with id {computer id}.".
##### **RemovePeripheral** Command
**Parameters**
- peripheralType – string
- computerId – int

**Functionality**<br>
Removes a peripheral, with the given type from the computer with that id, then removes the peripheral from the collection of peripherals.<br>
If it's successful, it returns "Successfully removed {peripheral type} with id { peripheral id}.".
 
##### **BuyComputer** Command
**Parameters**
- id – int

**Functionality**<br>
Removes a computer, with the given id, from the collection of computers.<br>
If it's successful, it returns ToString method on the removed computer.
##### **BuyBest** Command
**Parameters**
- budget – decimal

**Functionality**<br>
Removes the computer with the highest overall performance and with a price, less or equal to the budget, from the collection of computers.
If there are not any computers in the collection or the budget is insufficient for any computer, throws an ArgumentException with the message "_Can't buy a computer with a budget of ${budget}._"
If it's successful, it returns ToString method on the removed computer.
##### **GetComputerData** Command
**Parameters**
- id – int

**Functionality**<br>
If it's successful, it returns ToString method on the computer with the given id.
##### **Close** Command
**Functionality**<br>
Ends the program.
## Input / Output
You are provided with two interfaces, which will help you with the correct execution process of your program. The interface IEngine and the class, implementing this interface, should read the input and when the program finishes, this class should print the output. ICommandInterpreter and CommandInterpreter are responsible for executing a specific command. Call the appropriate method from the controller, and return the result to the engine class.<br>
You are given the Engine and CommandInterpreter classes with written logic in them. In order the code to be compiled, some parts are commented, don't forget to comment them out.
### Input
Below, you can see the format in which each command will be given in the input:
- AddComputer {computer type} {id} {manufacturer} {model} {price}
- AddComponent {computer id} {component id} {component type} {manufacturer} {model} {price} {overall performance} {generation}
- RemoveComponent {component type} {computer id}
- AddPeripheral {computer id} {peripheral id} { peripheral type} {manufacturer} {model} {price} {overall performance} {connection type}
- RemovePeripheral {peripheral type} {computer id}
- BuyComputer {id}
- BuyBestComputer {budget}
- GetComputerData {id}
- Close
### Output
Print the output, from each command, when issued. If an exception is thrown, during any of the commands' execution, print the exception message.
### Examples
<table><tr><th>Input</th></tr><tbody><tr><td>
AddComputer Laptop 4 Asus ROG 700<br>
AddComponent 4 3 CentralProcessingUnit Intel Xeon 1600 82 9<br>
AddComponent 4 6 Motherboard Asus ROG 1250 70 8<br>
AddComponent 4 7 PowerSupply Fortron FSP 700 70 2<br>
AddComponent 4 10 RandomAccessMemory Kingston HyperX 900 80 4<br>
AddComponent 4 13 SolidStateDrive Samsung Evo 800 85 7<br>
AddComponent 4 17 VideoCard Nvidia GeForce 2000 97 9<br>
AddPeripheral 4 3 Headset Razer Thresher 300 70 AUX<br>
GetComputerData 4<br>
RemovePeripheral Headset 4<br>
BuyComputer 4
Close</td></tr></tbody>
<tr><th>Output</th></tr><tbody><tr><td>
Computer with id 4 added successfully.<br>
Component CentralProcessingUnit with id 3 added successfully in computer with id 4.<br>
Component Motherboard with id 6 added successfully in computer with id 4.<br>
Component PowerSupply with id 7 added successfully in computer with id 4.<br>
Component RandomAccessMemory with id 10 added successfully in computer with id 4.<br>
Component SolidStateDrive with id 13 added successfully in computer with id 4.<br>
Component VideoCard with id 17 added successfully in computer with id 4.<br>
Peripheral Headset with id 3 added successfully in computer with id 4.<br>
Overall Performance: 105.51. Price: 8250.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (6):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 9<br>
  Overall Performance: 87.50. Price: 1250.00 - Motherboard: Asus ROG (Id: 6) Generation: 8<br>
  Overall Performance: 73.50. Price: 700.00 - PowerSupply: Fortron FSP (Id: 7) Generation: 2<br>
  Overall Performance: 96.00. Price: 900.00 - RandomAccessMemory: Kingston HyperX (Id: 10) Generation: 4<br>
  Overall Performance: 102.00. Price: 800.00 - SolidStateDrive: Samsung Evo (Id: 13) Generation: 7<br>
  Overall Performance: 111.55. Price: 2000.00 - VideoCard: Nvidia GeForce (Id: 17) Generation: 9<br>
 Peripherals (1); Average Overall Performance (70.00):<br>
  Overall Performance: 70.00. Price: 300.00 - Headset: Razer Thresher (Id: 3) Connection Type: AUX<br>
Successfully removed Headset with id 3.<br>
Overall Performance: 105.51. Price: 7950.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (6):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 9<br>
  Overall Performance: 87.50. Price: 1250.00 - Motherboard: Asus ROG (Id: 6) Generation: 8<br>
  Overall Performance: 73.50. Price: 700.00 - PowerSupply: Fortron FSP (Id: 7) Generation: 2<br>
  Overall Performance: 96.00. Price: 900.00 - RandomAccessMemory: Kingston HyperX (Id: 10) Generation: 4<br>
  Overall Performance: 102.00. Price: 800.00 - SolidStateDrive: Samsung Evo (Id: 13) Generation: 7<br>
  Overall Performance: 111.55. Price: 2000.00 - VideoCard: Nvidia GeForce (Id: 17) Generation: 9<br>
 Peripherals (0); Average Overall Performance (0.00):</td></tr></tbody>
<tr><th>Input</th></tr><tbody><tr><td>
AddComputer Laptop 4 Asus ROG 700<br>
AddComputer Tablet 5 Asus ROG 700<br>
AddComputer Laptop 0 Asus ROG 700<br>
AddComputer Laptop 4 Asus ROG 700<br>
AddComputer Laptop 7 Asus ROG 0<br>
AddComponent 4 3 CentralProcessingUnit Intel Xeon 1600 82 10<br>
AddComponent 55 33 CentralProcessingUnit Intel Xeon 1600 82 10<br>
AddComponent 4 3 CentralProcessingUnit Intel Xeon 1600 82 10<br>
AddComponent 4 30 InvalidComponent Intel Xeon 1600 82 10<br>
AddComponent 4 0 CentralProcessingUnit Intel Xeon 0 82 10<br>
AddComponent 4 -1 CentralProcessingUnit Intel Xeon 0 82 10<br>
AddComponent 4 30 CentralProcessingUnit Intel Xeon 0 82 10<br>
AddComponent 4 30 CentralProcessingUnit Intel Xeon 1600 0 10<br>
AddComponent 4 13 SolidStateDrive Samsung Evo 800 85 8<br>
RemoveComponent Motherboard 4<br>
RemoveComponent SolidStateDrive 1<br>
RemoveComponent SolidStateDrive 4<br>
GetComputerData 100<br>
GetComputerData 4<br>
BuyComputer 4<br>
BuyComputer 4<br>
Close</td></tr></tbody>
<tr><th>Output</th></tr><tbody><tr><td>
Computer with id 4 added successfully.<br>
Computer type is invalid.<br>
Id can not be less or equal than 0.<br>
Computer with this id already exists.<br>
Price can not be less or equal than 0.<br>
Component CentralProcessingUnit with id 3 added successfully in computer with id 4.<br>
Computer with this id does not exist.<br>
Component with this id already exists.<br>
Component type is invalid.<br>
Id can not be less or equal than 0.<br>
Id can not be less or equal than 0.<br>
Price can not be less or equal than 0.<br>
Overall Performance can not be less or equal than 0.<br>
Component SolidStateDrive with id 13 added successfully in computer with id 4.<br>
Component Motherboard does not exist in Laptop with Id 4.<br>
Computer with this id does not exist.<br>
Successfully removed SolidStateDrive with id 13.<br>
Computer with this id does not exist.<br>
Overall Performance: 112.50. Price: 2300.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (1):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 10<br>
 Peripherals (0); Average Overall Performance (0.00):<br>
Overall Performance: 112.50. Price: 2300.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (1):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 10<br>
 Peripherals (0); Average Overall Performance (0.00):<br>
Computer with this id does not exist.</td></tr></tbody>
<tr><th>Input</th></tr><tbody><tr><td>
AddComputer DesktopComputer 1 Asus Huracan 500<br>
AddComponent 1 1 CentralProcessingUnit Ryzen 3950 1700 80 10<br>
AddComponent 1 4 Motherboard MSI MEG 1700 80 7<br>
AddComponent 1 16 VideoCard Nvidia Quadro 4000 90 6<br>
AddPeripheral 1 2 Monitor Dell S27 800 60 HDMI<br>
AddComputer Laptop 4 Asus ROG 700<br>
AddComponent 4 3 CentralProcessingUnit Intel Xeon 1600 82 11<br>
AddComponent 4 6 Motherboard Asus ROG 1250 70 7<br>
AddComponent 4 17 VideoCard Nvidia GeForce 2000 97 8<br>
AddPeripheral 4 3 Headset Razer Thresher 300 70 Bluetooth<br>
AddComputer DesktopComputer 2 Acer GX 490<br>
AddComponent 2 9 PowerSupply Corsair Hydro 200 40 8<br>
AddComponent 2 14 SolidStateDrive Samsung Evo 800 85 8<br>
AddPeripheral 2 5 Monitor Dell S27 800 60 HDMI<br>
GetComputerData 1<br>
GetComputerData 4<br>
GetComputerData 2<br>
BuyBestComputer 6000<br>
GetComputerData 4<br>
Close</td></tr></tbody>
<tr><th>Output</th></tr><tbody><tr><td>
Computer with id 1 added successfully.<br>
Component CentralProcessingUnit with id 1 added successfully in computer with id 1.<br>
Component Motherboard with id 4 added successfully in computer with id 1.<br>
Component VideoCard with id 16 added successfully in computer with id 1.<br>
Peripheral Monitor with id 2 added successfully in computer with id 1.<br>
Computer with id 4 added successfully.<br>
Component CentralProcessingUnit with id 3 added successfully in computer with id 4.<br>
Component Motherboard with id 6 added successfully in computer with id 4.<br>
Component VideoCard with id 17 added successfully in computer with id 4.<br>
Peripheral Headset with id 3 added successfully in computer with id 4.<br>
Computer with id 2 added successfully.<br>
Component PowerSupply with id 9 added successfully in computer with id 2.<br>
Component SolidStateDrive with id 14 added successfully in computer with id 2.<br>
Peripheral Monitor with id 5 added successfully in computer with id 2.<br>
Overall Performance: 116.17. Price: 8700.00 - DesktopComputer: Asus Huracan (Id: 1)<br>
 Components (3):<br>
  Overall Performance: 100.00. Price: 1700.00 - CentralProcessingUnit: Ryzen 3950 (Id: 1) Generation: 10<br>
  Overall Performance: 100.00. Price: 1700.00 - Motherboard: MSI MEG (Id: 4) Generation: 7<br>
  Overall Performance: 103.50. Price: 4000.00 - VideoCard: Nvidia Quadro (Id: 16) Generation: 6<br>
 Peripherals (1); Average Overall Performance (60.00):<br>
  Overall Performance: 60.00. Price: 800.00 - Monitor: Dell S27 (Id: 2) Connection Type: HDMI<br>
Overall Performance: 110.52. Price: 5850.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (3):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 11<br>
  Overall Performance: 87.50. Price: 1250.00 - Motherboard: Asus ROG (Id: 6) Generation: 7<br>
  Overall Performance: 111.55. Price: 2000.00 - VideoCard: Nvidia GeForce (Id: 17) Generation: 8<br>
 Peripherals (1); Average Overall Performance (70.00):<br>
  Overall Performance: 70.00. Price: 300.00 - Headset: Razer Thresher (Id: 3) Connection Type: Bluetooth<br>
Overall Performance: 87.00. Price: 2290.00 - DesktopComputer: Acer GX (Id: 2)<br>
 Components (2):<br>
  Overall Performance: 42.00. Price: 200.00 - PowerSupply: Corsair Hydro (Id: 9) Generation: 8<br>
  Overall Performance: 102.00. Price: 800.00 - SolidStateDrive: Samsung Evo (Id: 14) Generation: 8<br>
 Peripherals (1); Average Overall Performance (60.00):<br>
  Overall Performance: 60.00. Price: 800.00 - Monitor: Dell S27 (Id: 5) Connection Type: HDMI<br>
Overall Performance: 110.52. Price: 5850.00 - Laptop: Asus ROG (Id: 4)<br>
 Components (3):<br>
  Overall Performance: 102.50. Price: 1600.00 - CentralProcessingUnit: Intel Xeon (Id: 3) Generation: 11<br>
  Overall Performance: 87.50. Price: 1250.00 - Motherboard: Asus ROG (Id: 6) Generation: 7<br>
  Overall Performance: 111.55. Price: 2000.00 - VideoCard: Nvidia GeForce (Id: 17) Generation: 8<br>
 Peripherals (1); Average Overall Performance (70.00):<br>
  Overall Performance: 70.00. Price: 300.00 - Headset: Razer Thresher (Id: 3) Connection Type: Bluetooth<br>
Computer with this id does not exist.</td></tr></tbody></table>