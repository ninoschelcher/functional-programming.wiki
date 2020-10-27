## What is Functional Programming?
In Functional Programming you write your program with (pure) functions. Pure functions are functions that always has the same input and the same output, this means that these functions are more predictable and have less side-effects. Each functions has its own task to fullfil.  

## Higher Order Functions
Higher Order Functions are functions that take other functions as arguments or can return functions as their results. You can make your look way simpler when using Higher Order Functions. Instead of looping over your array to get all values, you can use `forEach()` to print all values to your console. Or instead of using `forEach` you can use `map()` to create a new array with the results of the provided function called on every element.

## What is my opinion and how did i use Functional Programming?
I think Functional Programming is pleasant to use. It's actually very natural to split up everything in functions that have their own little task/step to fulfill so it's not one big function with everything in it. It creates a good overview too of what your program does and what the flow is through all the functions.

For my own data cleaning exercise i split up the process in different functions for the corresponding 'state' of the data at that part. In these functions i've used several Higher Order Functions like `map()` `forEach()` `filter()` `concat()` which helped me a lot while cleaning the data. The program may already speak for itself by maybe only reading the names of the functions, the names of the functions should already tell you what they do in the program