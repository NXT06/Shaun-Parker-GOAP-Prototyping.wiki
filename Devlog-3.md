# Devlog 3 - Finalizing the System

## Goal
My goal for this week was to complete the implementation for the base GOAP system and add actions to make a simple prototype. Last week I was able to accomplish the basic functions for making my GOAP Planner class functional, but I it still required some finalizing touches to make it complete. I will be aiming to not only complete this class but to add a few GOAP Action classes to show how the system functions. 

## Planning
My first task was to begin adding action and goal priorities. This needs to sort through dictionaries to get the value of GOAP actions and goals, and then order them from highest priority to least. From here the planner can handle the rest, running tests in order of priorities. To help me visualize how this should work I created a simple diagram of the logic behind priorities. 

<img width="1274" height="562" alt="image" src="https://github.com/user-attachments/assets/42d1c94f-be26-4d4f-8ae4-6dd9191a730e" />

> Diagram of priority logic used by the planner. Numbers within bubbles is their priority rank 

My first approach was to throw every element in each dictionary into a loop. From here I would have a separate empty list that I would continue to fill with items from the dictionary based on priority. This sounded simple enough on paper, but I ran into my first issue when I tried to effectively sort through every Key Value Pair in each Action's Dictionary. Below is diagram of what I needed to sort through each pass through the loop in order to find the priority of an Action. 

<img width="1042" height="463" alt="image" src="https://github.com/user-attachments/assets/2b037d8e-eb98-4b2a-8e76-83c41ee7a393" />

Currently, my Planner sorts through tests Actions and Goals based on their position within the editor. This is due to the Agent providing it with direct references to the AI's components. To order them based on priority, I wanted to find the most efficient way to organize them based on the key values within each dictionary. 

## Research
As if I wasn't already using an overwhelming amount of different data types, I decided to also implement Stacks. The main appeal of stacks in terms of my priorities was that I can simply add actions on top of each other, always removing from the top first. This meant I could start at the lowest priority action and continue adding higher priority actions on top of them. When I needed to test paths in the Planner, I should be able to always start at the top of the stack to ensure I'm always testing the highest priority action first. 

<img width="658" height="52" alt="image" src="https://github.com/user-attachments/assets/a7c3b596-1afd-40b3-a276-1a9b2dd1f6c7" />

However, while stacks should work for storing the correct order, I still needed a way to get that order. I wasn't sure how to sort through dictionaries, but after researching I found out that there are tons of LINQ functions that allow you to sort through data collections. The one I specifically honed in on was the use of OrderBy() function. Dictionaries themselves don't contain a specific index order like lists or arrays do, but there are means to temporarily order them and store them in something that can order them permanently, such as a Stack.

<img width="536" height="343" alt="image" src="https://github.com/user-attachments/assets/f4380104-7929-4d75-a514-75d420a95aa4" />

In my code, I've created a separate dictionary that only holds the Action and it's highest priority value. Below I will go into further detail, but in terms of the OrderBy() it takes in the value of every element in the dictionary and orders each pair based on value. From here I simply grab the lowest value by using the First() function and add it to my ordered Stack while removing it from the dictionary. I then repeat this process until my Stack holds every action and has them ordered by highest to lowest priority.

## Results

Most of this week's work consisted of improving my Planner, Action and Agent classes. I spent quite a bit of time reworking my logic surrounding the planner to get my priorities working right. At first I attempted to solve the logic on my own without looking at any new techniques, but I kept running into the same issues of my functions becoming overly convoluted. To avoid this I researched deeper into LINQ functions as shown above, and found quite a few techniques I could implement into my classes.  

### Action
<img width="468" height="569" alt="image" src="https://github.com/user-attachments/assets/98923437-3d9b-492e-9796-3427df525bbc" />

> PriorityCondition function within the GOAPAction class

My main addition to this class was this Priority Condition function, which is meant to return the highest value of it's Action. Originally I attempted put all this logic into the Planner class, obtaining this value with each iteration. This however because very messy quickly, so my next idea was to implement it into the Action class so that each child class that inherits from it will also have this function. This function works first finding the highest value within the condition dictionary, and then checking each key value pair in the dictionary to find which condition has the highest value. If 2 values are the same, it randomly selects between them.

### Planner

<img width="650" height="490" alt="image" src="https://github.com/user-attachments/assets/387e235f-c380-454e-905e-445d79055d30" />

> CheckForPriority Function within the GOAPPlanner class

Quite a bit of work was done in this class to incorporate priorities into it. The main function being Check For Priority function that works hand in hand with the Action class's Priority Condition function shown above. This function returns a Stack ordered by priority based on the actions provided to it. It does this by creating a temporary dictionary that holds every available action and it's highest condition priority value obtained by the Priority Condition function. From here it uses the LINQ OrderBy function shown earlier to check through every pair in the dictionary and return order them by priority value. Each pass through the loop pushes the highest priority Action into the Stack, removing it from the dictionary so that the next highest value can be found. It then returns as a perfectly ordered Stack that can be used elsewhere. 

<img width="761" height="239" alt="image" src="https://github.com/user-attachments/assets/1003d32c-6c59-46f8-adf5-ba4e682b9407" />

### Agent











