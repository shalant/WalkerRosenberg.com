# Walker's missions

Your controls are in `src/walker-controls.js`.

Every mission works the same way: **guess** what will happen, **change** it, **save** (Ctrl+S), **scroll** to test.

## [ ] 1. Moon jump
Make `JUMP_HEIGHT` 300. Then find the biggest jump where you can still see the cube.

## [ ] 2. Early bird
Make `JUMP_WIDTH` 300. Does the cube jump sooner or later? Now try 20. Does it still clear the spikes?

## [ ] 3. Spin doctor
Make the cube spin backwards. Then make it not spin at all.

## [ ] 4. New skin
Change `CUBE_COLOR`. Color names work too, like `'hotpink'` or `'gold'`.

## [ ] 5. Math boss: bend the jump
The cube's height uses this rule:

    height = JUMP_HEIGHT × (1 − (distance ÷ JUMP_WIDTH) ^ JUMP_CURVE)

`distance` is how far the cube is from the middle of the spikes.

- How high is the cube when `distance` is 0?
- How high is it when `distance` equals `JUMP_WIDTH`?
- With the normal numbers, how high is it when `distance` is 60?

Now try `JUMP_CURVE` at 1, then 8. Draw each jump on paper before you test it.

## [ ] 6. Your jump
Invent a jump, give it a name, and show someone.

My jump is called: ______________
