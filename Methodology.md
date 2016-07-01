# Methodology

## In the bucket

All the ideas should put as tasks in a bucket. Even though they are all mixed together, they don't all have the same status : 
* An *advancement* number indicates how important is this in the improvement
* There is a hierarchy : some steps are part of other ones
* There is different kind of steps : 'implementations', 'design', 'review', 'evaluation', 'planning', 'research', etc...

Some of the steps are recurrent, and should be performed on a regular basis.
Other steps will have deadlines that it would be nice to respect.

## Working on it

1. Chose a task in the bucket
2. Make sure it is an 'atomic' task : it should only add one 'thing'. All the excess should be put back in the bucket
3. Do it
4. Review it, write down the lessons, quickly rethink about the global project and tasks left
5. Start again

### 'implementation' tasks

1. Analyse requirements and decide precise, clear and SIMPLE specifications : what is that functionality precisely
2. Write the interface of the added functionality - or define where will the change be seen
3. Write some tests to verify that the functionality is precisely implemented through the defined interface
4. Design the code, make a squeleton of the code to write and write the documentation
5. Implement everything, making sure all the tests pass
     * no need to write it 'perfectly' here, do it fast and remember the areas need to be improved (for style, future-proofness or perf)
     * DO NOT ADD functionality here. Simply write them down in the functionality bucket
6. Eventually add more unit tests to make sure that the code is completely clean.
7. Clean the code, see if there is any parts that I can improve (be careful not to do optimization here, just improve code quality.
8. Make sure all unit tests still pass, double check the documentation
9. Do some global, integrated testing : can I play with the thing ?

