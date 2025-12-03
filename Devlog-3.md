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

<img width="598" height="899" alt="image" src="https://github.com/user-attachments/assets/6a0cf96a-2c0d-4727-806b-aeccfdc1d14a" />

> ExecutePlan Function of the GOAPAgent class

A lot of new logic was added to the Execute Plan function to ensure that the plan delivered by the Planner was executed properly. My main focus was ensuring that the Agent would be able to know when the plan was still achievable based on the current action. To accomplish this I used the IsCompleted and IsAchievable booleans. IsCompleted needs to be incorporated into every Action class, as shown below with the Chase Action class. 

<img width="398" height="287" alt="image" src="https://github.com/user-attachments/assets/08f3f0c6-7861-479f-98b2-9a4939305610" />

> ExecuteAction Function in the GAChase class

This boolean must be set to true whenever the action has deemed itself to be completed. Once it has, the Agent will read this and run it's PostPerform function before moving onto the next Action. IsAchievable works as it's opposite, always remaining true unless the Action can no longer be completed. This likely will only be caused by outside factors, including World States or other AI. When the Agent detects IsAchievable as false, it will stop all operations in the Action and call the RePlan function. 

<img width="391" height="112" alt="image" src="https://github.com/user-attachments/assets/028ff272-87ea-4ea8-9ab2-2547ebaaab7a" />

This function simply removes all the current plan and action, and then requests a new plan from the Planner. Each Action script doesn't need an Update function, as the Agent will run the Action's Execute Action abstract function each frame. This ensures cohesive modularity when creating new Action classes that derive from the parent class, as all functions will be run within abstract classes controlled by the Agent. Another feature I added to the Agent class was a timer for cancelling actions after a specific amount of time has passed. This simply obtains the timeout variable from each class an runs a timer on the agent, calling for a RePlan every time the timer runs out. This ensures the AI can't be stuck in an infinite loop unable to get a new plan. 

## Results

For the purpose of this prototype, I created 3 simple Action classes that the Planner would utilize. These included a Patrol, Chase, and Attack class. Each class uses the abstract classes provided by the parent Action class to perform different actions. In editor I included some visualization to help with bug testing and ensure the Planner was operating properly. 

<img width="699" height="480" alt="image" src="https://github.com/user-attachments/assets/1d7b5fb5-52d2-41d1-b1ae-7d08e044823e" />

> In editor view of the project

I currently have a simple scene containing enemy AI prefabs that can easily be implemented into any scene. By simply moving the player object around using the editor I can observe the AI's behavior as shown below. 

![GOAP test](https://github.com/user-attachments/assets/4b0c51f0-f52c-4684-81de-6e636dd908c9)

> In game demo of GOAP AI






