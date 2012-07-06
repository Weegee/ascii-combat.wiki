Obstacles are the first type of "hostile" entities the player will be confronted with. They don't have any type of artificial intelligence, they rather fly around and are able to cause different amounts of damage to the player. This wiki page shows a list of all obstacle types together with their respective features.

## Regular

* **Description:** The definition of "boring". They deal very few damage, don't have any special abilities and reward you with a pathetic amount of experience. They are also the most common obstacles.
* **Appearance:** White `O`, black background
* **Base HP:** 5
* **Base damage:** 5
* **Base EXP:** 5
* **Movement:** Straight from one side of the playing field to the other, 1 field/sec
* **Special ability:** None

## Speed

* **Description:** Drugs are bad, m'kay - and this obstacle type shows why. Being the fastest moving entity, Speed obstacles are able to deal a lot of damage. Watch out!
* **Appearance:** White `S`, black background
* **Base HP:** 10
* **Base damage:** 30
* **Base EXP:** 20
* **Movement:** Same as regular obstacles, 10 fields/sec
* **Special ability:** None

## Tank

* **Description:** The name says everything: Shoot at it until it dies.
* **Appearance:** Bold white `T`, black background
* **Base HP:** 75
* **Base damage:** 25
* **Base EXP:** 50
* **Movement:** Same as regular obstacles, 0.5 fields/sec
* **Special ability:** None

## Invincible

* **Description:** You should be happy that this one is not an enemy!
* **Appearance:** Bold black `G`, white background
* **Base HP:** -1
* **Base damage:** -1
* **Base EXP:** 1000000
* **Movement:** Same as regular obstacles
* **Special ability:** Can't be destroyed, kills the player in one hit

## Burning

* **Description:** Hot and greasy! Don't bother touching this obstacle, or you will be ignited immediately.
* **Appearance:** White `~`, red background
* **Base HP:** 15
* **Base damage:** 15
* **Base EXP:** 15
* **Movement:** Same as regular obstacles, 2 fields/sec
* **Special ability:** Changes the player status to _burning_ when colliding

## Freezing

* **Description:** Ice cold. Rock-solid. You can feel the Siberian winter coming out of this thing.
* **Appearance:** White `F`, cyan background
* **Base HP:** 25
* **Base damage:** 15
* **Base EXP:** 15
* **Movement:** Same as regular obstacles
* **Special ability:** Changes the player status to _paralysed_ when colliding

## Electrified

* **Description:** Fast and dangerous. You shouldn't come too close to them, or you'll be hit by a spark.
* **Appearance:** Black `+`, yellow background
* **Base HP:** 15
* **Base damage:** 20
* **Base EXP:** 15
* **Movement:** Same as regular obstacles, 3 fields/sec
* **Special ability:** Deals damage to the player if he's right beside the obstacle (no block between player and obstacle), changes the player status to _paralysed_ when colliding

## Poisoned

* **Description:** Slow, crawls along the field and zombifies innocent, unaware regular obstacles surrounding them. Absolutely disgusting.
* **Appearance:** White `X`, green background
* **Base HP:** 25
* **Base damage:** 10
* **Base EXP:** 15
* **Movement:** Same as regular obstacles, 0.5 fields/sec
* **Special ability:** Turns regular obstacles into poisoned ones if they are next to the poisoned obstacle (similar to the damage the player receives from the Electrified obstacle), changes the player status to _poisoned_ when colliding