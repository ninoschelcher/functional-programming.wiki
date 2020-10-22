## Pre-work

**[Code for practice can be found here](https://github.com/ninoschelcher/functional-programming/blob/main/cleanup.js)**

To practice with cleaning up data with functional programming we got handed the survey from information design to try clean some data. There were a lot of rows to pick from, i've chosen for the **favourite color** row because its not the easiest and not the hardest row either. Before i got into coding i wrote down the possible 'trouble' i would come up against while cleaning data.

![](https://github.com/ninoschelcher/functional-programming/blob/main/media/datacleaning.png)

## Cleaning the data

After doing some pre-work i opened my VSCode and started coding. I've never really worked with a json file that was this big, so i was already thinking about how to get this file into my JS file since this was a JSON file. I tried it with fetch the first time which worked but i wanted to make the code as easy as possible for myself. Later on i learned that it was possible to just save it as a variable so you could use it in another file (Thanks Laurens 😄) which is the way i used to load in my data. 

After i figured out how to get my data into my JS file to use i wrote down the functions i was gonna use for handling and cleaning the data. I wanted to split these up in different chronological steps:

* Getting the correct row from the survey (In this case favourite colour)
* Removing invalid entries ('', /, 0,)
* Formatting the rest of the entries (Missing #, fully written colours)
* Loading all colours into DOM (To make it look like a colour palette in the browser 🤠 )
