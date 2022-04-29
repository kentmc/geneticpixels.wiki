\* denotes a configurable value

**Map**
- Consists of 256* x 256* pixels, where each pixel contains either:
- - An empty space.
- - An Organism.
- - A piece of Food.

**Food**
- There is always 500* pieces of Food on the Map at any time.
- When eaten by an Organism, a new piece of Food will spawn at a random position on the Map.
- Cannot move.

**Step**
- A single step forward in time where Organisms can move around, eat Food and die.

**Organism**
- There is always 100* Organisms on the map at any time.
- Starts with 0 hunger, increases hunger by 1 for each Step and dies when hunger reaches 100*.
- When dead, it is removed from the Map and a new Organism spawns at a random position on the Map.
- Eats any Food it meets, causing its hunger to become 0.
- Performs an Action every Step by evaluating its DNA with respect to a number of Inputs.
- When created, it is given a clone of the DNA from Organism that has lived the most Steps (might not be alive) with Mutations.

**Action**
- An action is a single step in one of the four directions up, down, left, right or the decision to stand still.

**Inputs**
- An Organism has the following Inputs - each Input can either be true or false: 
- - Whether the last map boundary it was positioned at was all the way up, down, left or right (4 Inputs).
- - Whether a random chance of 1/2, 1/4, 1/8 or 1/16 happens (4 Inputs).
- - Whether it's hunger is above 20, 40, 60 or 80 (4 Inputs).

**DNA**
- A sequence of a 1000* digits encoding a number of Instructions. Each digit is either 0, 1, 2 or 3.
- Evaluating DNA causes an Organism to decide what Action to perform based on a number of Inputs.


**Mutations**
- First step of mutating DNA considers each digit. By a chance of 10%*, each digit considered will be set to a random digit of 1, 2, 3 or 4.
- Last step of mutating DNA will only happen in 10%* of cases. If it happens, two random positions on the DNA is selected, and every digit between those positions are set to a random digit of 1, 2, 3 or 4.

**Evaluating DNA**
- DNA is evaluated from left to right, one digit at a time until reaching a MOVE or STAND STILL Instruction. Reaching the end of the DNA is implicitly a STAND STILL Instruction.
- Each Step, every DNA is evaluated.
- Since evaluation is from left to right, and a JUMP instruction only can jump to the right, cycles / infinite loops cannot happen.


**Instructions**

INSTRUCTION:
1. MOVE
2. if CONDITION then INSTRUCTION
3. leap INTEGER instructions forward
4. STAND STILL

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
1. true if last wall hit was to the left
2. true if last wall hit was to the up
3. true if last wall hit was to the right
4. true if last wall hit was to the down

RANDOM_CONDITION:
1. true with 1/2 chance, return true
2. true with 1/4 chance, return true
3. true with 1/8 chance, return true
4. true with 1/16 chance, return true

HUNGER_CONDITION:
1. true if hunger > 20
2. true if hunger > 40
3. true if hunger > 60
4. true if hunger > 80

CAN_SEE_FOOD_CONDITION:
1. true if food is visible within 10* steps left
2. true if food is visible within 10* steps up
3. true if food is visible within 10* steps right
4. true if food is visible within 10* steps down

INTEGER:
the value of the 4 next instructions in base 4.
- Example: 0000 = 0
- Example: 3333 = 255
- Example: 1023 = 75

**Example program**

The DNA
`2411124313`
encodes the Instructions
`if food is visible within 10 steps left then move left if food is visible within 10 steps right then move right`






