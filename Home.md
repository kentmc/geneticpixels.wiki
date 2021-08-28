**There is a map**
The map consists of 256 x 256 pixels, where each pixel contains either:
- an empty space
- a piece of food
- an organism

**Cycles**
Everything on the map is updated synchronously during a cycle.
Cycles happens sequentially

**Food**
Food spawns at random positions such that there will always be 300 pieces of food on the map at any time.
Food never gets old and cannot move.

**Organisms**
Organisms need food to survive. They start with 0 hunger and dies when reaching 100 hunger. 
Each cycle, every organism's hunger increases by 1.
When an organism is positioned at the same pixel as a piece of food, it eats it, resetting its hunger to 0, and causing the food to be removed from the map.

Each cycle an organism can perform a single action, which is either a single step in one of 4 directions (left, up, right, down), or the decision to stand still. The chosen action is determined every cycle by interpreting the DNA. Whenever an organism is created, it is given the DNA of the oldest living organism (in all time) with a set of random modifications.

The DNA of an organism consists of 1000 digits, where each digit is either 0, 1, 2 or 3.
The digits encode a sequence of instructions, and are interpreted from left to right. As soon as an ACTION instruction is met, the organism will perform the given action for the current cycle.

The instruction set is:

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
3. with 1/16 chance, return true
4. with 1/32 chance, return true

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





