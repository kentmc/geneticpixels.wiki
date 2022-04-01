**Map**
- Consists of 256 x 256 pixels, where each pixel contains either:
- - An empty space.
- - An Organism.
- - A piece of Food.

**Food**
- There is always the same amount of Food on the Map at any time.
- When eaten by an Organism, a new piece of Food will spawn at a random position on the Map.
- Cannot move.

**Cycle**
- A single step forward in time

**Organism**
- There is always the same amount of Organisms on the map at any time.
- Starts with 0 hunger, increases hunger by 1 for each Cycle and dies when hunger reaches a predefined number.
- When dead, it is removed from the Map and a new Organism spawns at a random position on the Map.
- Eats any Food at the same position on the Map as itself, resetting its hunger to 0.
- Performs an action every cycle by evaluating it's DNA

**DNA**
- A sequence of a configurable amount of digits where each digit is 0, 1, 2 or 3.
- Determines the Action an Organism performs each Cycle based on its Inputs.

**Action**
- An action is a single step in one of the four directions up, down, left, right or the decision to stay in place.

**Inputs**
- An Organism can use a number of Inputs to decide what Action to choose: 
- - Whether the last map boundary it was positioned at was all the way up, down, left or right.
- - Whether a random chance of 1/2, 1/4, 1/8 or 1/16 happens.
- - Whether it's hunger is above 20, 40, 60 or 80.

Each cycle an organism can perform a single action, which is either a single step in one of 4 directions (left, up, right, down), or the decision to stand still. The chosen action is determined every cycle by interpreting the DNA. Whenever an organism is created, it is given the DNA of the oldest living organism (in all time) with a set of random modifications.

The DNA of an organism consists of 1000 digits, where each digit is either 0, 1, 2 or 3.
The digits encode a sequence of instructions, and are interpreted from left to right. As soon as an ACTION instruction is met, the organism will perform the given action for the current cycle.

**The instruction set**
looks like this:

INSTRUCTION:
1. MOVE
2. if CONDITION then INSTRUCTION
3. leap INTEGER instructions forward
4. stand still

MOVE:
1. move left
2. move up
3. move right
4. move down

CONDITION:
1. LAST_WALL_HIT_CONDITION
2. RANDOM_CONDITION
3. HUNGER_CONDITION
4. CAN_SEE_FOOD_CONDITION

LAST_WALL_HIT_CONDITION:
1. if last wall hit was to the left
2. if last wall hit was to the up
3. if last wall hit was to the right
4. if last wall hit was to the down

RANDOM_CONDITION:
1. with 1/2 chance, return true
2. with 1/4 chance, return true
3. with 1/8 chance, return true
4. with 1/16 chance, return true

HUNGER_CONDITION:
1. if hunger > 20, return true
2. if hunger > 40, return true
3. if hunger > 60, return true
4. if hunger > 80, return true

CAN_SEE_FOOD_CONDITION:
1. food visible within 10 steps left
2. food visible within 10 steps up
3. food visible within 10 steps right
4. food visible within 10 steps down

INTEGER:
the value of the 4 next instructions in base 4.
- Example: 0000 = 0
- Example: 3333 = 255
- Example: 1023 = 75





