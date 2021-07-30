# WarCroft
## Task 1: Structure (50 points)
### Item
This is a base class for any items and it should not be able to be instantiated.<br>
This class is already implemented for you in the skeleton! All that is left for you is to implement the **FirePotion** and **HealthPotion** child classes.
### HealthPotion
The health potion is a type of item. It always has a weight of 5.
#### Behavior
Each HealthPotion has the following behavior:

**void AffectCharacter(Character character)**<br>
For an item to affect a character, the character needs to be **alive**.<br>
The character’s health gets **increased by 20** points.

**Constructor**<br>
An item should be able to be instantiated without any parameters.
### FirePotion
The Fire potion is a type of item. It always has a weight of 5.
#### Behavior
Each FirePotion has the following behavior:

**void AffectCharacter(Character character)**<br>
For an item to affect a character, the character needs to be **alive**.<br>
The character’s health gets **decreased by 20** points. If the character’s health drops to zero, the character dies (IsAlive => false).

**Constructor**<br>
A FirePotion should be able to be instantiated without any parameters.
### Bag
This is a base class for any bags and it should not be able to be instantiated.

#### Data
- Capacity – an integer number. Default value: 100
- Load – Calculated property. The sum of the weights of the items in the bag.
- Items – Read-only collection of type Item
#### Behavior
Each bag has the following behavior:

**void AddItem(Item item)**<br>
If the current load + the weight of the item attempted to be added is greater than the bag’s capacity, throw an InvalidOperationException with the message "_Bag is full!_"

If the check passes, the item is added to the bag.

**Item GetItem(string name)**<br>
If no items exist in the bag, throw an InvalidOperationException with the message "_Bag is empty!_"

If an item with that name doesn’t exist in the bag, throw an ArgumentException with the message "_No item with name {name} in bag!_"

If both checks pass, the item is removed from the bag and returned to the caller.

**Constructor**<br>
A Bag should take the following values upon initialization:
```c#
int capacity
```
### Backpack
This is a type of bag with **100 capacity**.
### Satchel
This is a type of bag with **20 capacity**.
### Character
This is a base class for any characters and it should not be able to be instantiated. The class is just started in the skeleton so you will have to finish it. 
#### Data
- Name – a string (cannot be null or whitespace).
    - Throw an ArgumentException with the message "_Name cannot be null or whitespace!_"
- BaseHealth – a floating-point number – the starting and also the maximum health a character can have
- Health – a floating-point number (current health).
    - Health (current health) should never be more than the BaseHealth or less than 0. 
- BaseArmor – a floating-point number – the starting armor a character has
- Armor – a floating-point number (current armor)
    - Armor – the current amount of armor left – can not be less than 0.
- AbilityPoints – a floating-point number
- Bag – a parameter of type Bag
- IsAlive – boolean value (default value: **True**)
#### Behavior
Each character has the following behavior:

**void TakeDamage(double hitPoints)**<br>
For a character to take damage, they need to be **alive**.

The character takes damage equal to the hit points. Taking damage works like so:<br>
The character’s armor is reduced by the hit point amount, then if there are still hit points left, they take that amount of health damage.<br>
If the character’s health drops to zero, the character dies (IsAlive become false)

Example: Health: 100, Armor: 30, Hit Points: 40  Health: 90, Armor: 0

**void UseItem(Item item)**<br>
For a character to use an item, they need to be **alive**.

The item affects the character with the item effect.

**Constructor**<br>
A character should take the following values upon initialization:
```c#
string name, double health, double armor, double abilityPoints, Bag bag
```
### Warrior
The Warrior is a special class, who can attack other characters (implements **IAttacker**).
#### Data
The Warrior class always has **100 Base Health**, **50 Base Armor**, **40 Ability Points**, and a **Satchel** as a bag.

**Constructor**<br>
The Warrior only needs a name for initialization:
```c#
string name
```
#### Behavior
The warrior only has one special behavior (every other behavior is inherited):

**void Attack(Character character)**<br>
For a character to attack another character, **both** of them need to be **alive**.

If the character they are trying to attack is the same character, throw an InvalidOperationException with the message "_Cannot attack self!_"

If all of those checks pass, the receiving character takes damage equal to the attacking character’s ability points. The damage is subtracted from the armor points first and once there are no more armor points, from the health points of the receiver.  
### Priest
The Priest is a special class, who can heal other characters (implements **IHealer**).
#### Data
The Priest class always has **50 Base Health**, **25 Base Armor**, **40 Ability Points**, and a **Backpack** as a bag.

**Constructor**<br>
The Priest only needs a name for initialization:
```c#
string name
```
#### Behavior
The Priest only has one special behavior (every other behavior is inherited):

**void Heal(Character character)**<br>
For a character to heal another character, **both** of them need to be **alive**.

If this is true, the receiving character’s health increases by the healer’s ability points.
## Task 2: Business Logic (150 points)
## The Controller Class
The business logic of the program should be concentrated around several commands. Implement a class called **WarController**, which will hold the main functionality.

The War Controller keeps track of the **character party** and the **item pool** (the items in the game, which can be picked up).

Note: The WarController class SHOULD NOT handle exceptions! The tests are designed to expect exceptions, not messages!
The main functionality is represented by these public methods:

Note: WarController class methods are called from the Engine so these methods must NOT receive the command parameter (the first argument from the input line) as part of the arguments!
### Commands
There are several commands that control the business logic of the application and you are supposed to build. 
They are stated below.
#### JoinParty Command
**Parameters**
- characterType – string
- name – string

**Functionality**<br>
Creates a character and adds them to the party.

If the character type is invalid, throw an ArgumentException with the message "_Invalid character type "{characterType}"!_"

Returns the string "_{name} joined the party!_"
#### AddItemToPool Command
**Parameters**
- itemName – string

**Functionality**<br>
Creates an item and adds it to the item pool.

If the item type is invalid, throw an ArgumentException with the message "_Invalid item "{name}"!_"

Returns the string "_{itemName} added to pool._"
#### PickUpItem Command
**Parameters**
- characterName – string

**Functionality**<br>
Makes the character with the specified name pick up the last item in the item pool and add it to his/her bag.

If the character doesn’t exist in the party, throw an ArgumentException with the message "_Character {name} not found!_"

If there are no items left in the pool, throw an InvalidOperationException with the message "_No items left in pool!_"

Returns the string "_{characterName} picked up {itemName}!_"
#### UseItem Command
**Parameters**
- characterName – a string
- itemName – string

**Functionality**<br>
Makes the character with that name use an item with that name from their bag.

If the character doesn’t exist in the party, throw an ArgumentException with the message "_Character {name} not found!_"

The rest of the exceptions should be processed by the called functionality (empty bag, etc.)

Returns the string "_{character.Name} used {itemName}._"
#### GetStats Command
**Parameters**
- No parameters.

**Functionality**<br>
Returns info about all characters, sorted by whether they are alive (descending), then by their health (descending).

The format of a single character is:<br>
"_{name} - HP: {health}/{baseHealth}, AP: {armor}/{baseArmor}, Status: {Alive/Dead}_"

Returns the formatted character info for each character, separated by a new line.
#### Attack Command
**Parameters**
- attackerName – string
- receiverName – string

**Functionality**<br>
Makes the attacker attack the receiver.

If any character doesn’t exist in the party, throw an ArgumentException with the message "_Character {name} not found!_"<be>
Check the Attacker first and then the receiver. 

If the attacker cannot attack, throw an ArgumentException with the message "_{attacker.Name} cannot attack!_"

The command output is in the following format:<br>
"_{attackerName} attacks {receiverName} for {attacker.AbilityPoints} hit points! {receiverName} has {receiverHealth}/{receiverBaseHealth} HP and {receiverArmor}/{receiverBaseArmor} AP left!_"

If the attacker ends up killing the receiver, add a new line, plus "_{receiver.Name} is dead!_" to the output.

Returns the formatted string
#### Heal Command
**Parameters**
- healerName – a string
- healingReceiverName – string

**Functionality**<br>
Makes the healer heal the healing receiver.

If any character doesn’t exist in the party, throw an ArgumentException with the message "_Character {name} not found!_".<be>
Check the Healer first and then the receiver. 

If the healer cannot heal, throw an ArgumentException with the message "_{healerName} cannot heal!_"

The command output is in the following format:<br>
"_{healer.Name} heals {receiver.Name} for {healer.AbilityPoints}! {receiver.Name} has {receiver.Health} health now!_"

Returns the formatted string.



