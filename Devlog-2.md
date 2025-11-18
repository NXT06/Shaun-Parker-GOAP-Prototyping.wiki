# Devlog 2 - Starting Implementation

## Goal

My goal for this week was to start implementing my own GOAP system using all the research and knowledge I've gained over the past weeks. While I knew everything about how GOAP systems work in theory, I knew that it would still pose a challenge as there are many concepts I've never used before. 

## Planning

I started out by making a diagram of what my basic AI enemy plan should look like in hopes to help me visualize what I needed to code. One very important feature of the diagram is that the logic runs in reverse from how you might believe an AI should think. As mentioned in the last devlog this is due to GOAP building logic working backwards from the goal it is trying to achieve to the current state of the world. 

<img width="1024" height="464" alt="image" src="https://github.com/user-attachments/assets/34595f6f-e22c-4214-ab1b-0c62ce36393d" />

> Basic plan for AI enemy

My first approach was to try to simplify my GOAP system down to it's bones. Later on I would start adding the rest of the system on top of it. This proved challenging for a few reasons. 1. GOAP systems rely on interconnected scripts that all give the main planner what it needs to give the AI a plan. Simplifying any of these scripts down will in turn leave holes in the planner. 2. Most implementation tutorials don't work on the bare minimum of each simultaneously, but rather they complete an entire script before moving on to the next. While I could blindly follow along, I wanted to ensure that I knew exactly how to implement a GOAP system on my own so I'm able to repeat it in the future.

To address these problems I came up with some short term solutions. To simplify the code down, I choose to use placeholders for the WorldState and Child Action classes. My first priority was to ensure my logic was working for the planner and agent relationship, meaning I didn't need to test using real world states or actions. For now these classes will just contain the bare minimum they need to pass into the planner, agent, and action classes. 

<img width="361" height="140" alt="image" src="https://github.com/user-attachments/assets/0d8b7b32-3a3e-4ff1-b29e-0a74ad3f9fd2" />
<img width="361" height="140" alt="image" src="https://github.com/user-attachments/assets/7c77da08-3a27-4f8c-8d5c-441f907b39f5" />

> Temporary WorldState and Child Action classes

With those out of the way my next task was to get my planner started. Looking back at the forementioned diagram, I needed the following logic to be implemented:

1. **Agent**. My Agent class is responsible for 3 jobs. These are obtaining the current world state in regards to the AI, obtaining all the available actions attached to it's game object, and requesting a plan from the planner script using it's world states and actions.

2. **Action**. My Action class is responsible for creating a base for all other actions that allows them to communicate with the agent and planner. Because the action class will be abstract, it is purely meant to be a preset base for other actions in which they can inherit from and then be placed onto an AI. 

3. **Planner**. The most vital class, my Planner class is responsible from receiving data from the agent class and returning an action queue that can be run by the agent. This class will require lots of logic to ensure that it can make connections between actions and ensure that world states are always being considered. 

## Research

There were a few unknowns I encountered during the implementation. I often looked back at Holistic3D's GOAP tutorial for insights but because I had made significant changes in my system, it was often of little help. Instead I looked throughout Unity's documentation to find functions I could implement. One that I found particularly useful was the concept of recursion. 

<img width="594" height="477" alt="image" src="https://github.com/user-attachments/assets/70835076-d5ec-47d1-a27d-56d34bfa2373" />

Recursion consists of calling a function from itself, creating a semi infinite loop, similar to using Update(). In my case I needed to repeatedly check through the list of available actions and choose the ones that fit within the queue. While I could simply write out the same foreach loop several times to account for the max number of actions on an agent, I instead created the Permute function shown above. This function's job is to find the next possible action to add to the queue based on the previous action. In the cases where the next possible action also required an action before it, it would call the function again but instead replace the previous action with the current one. Thus creating recursion. 

## Results

After many hours of implementation, it's clear to say that the logic behind a GOAP system is no walk in the park. While the Agent and Action classes didn't take too much time to implement, the real challenge came with trying to solve the logic behind the Planner. Much of the planner consists of scanning through dictionaries within lists within queues to order the actions provided. I have managed to complete most of the logic behind the planner logic, but I will still need to implement checks to make sure plans are currently possible. 

### Agent

<img width="409" height="475" alt="image" src="https://github.com/user-attachments/assets/a6d9da0e-b35b-4cd5-a32f-b241661e61a7" />

> Variables for the Agent class

Currently the Agent class successfully obtains actions attached to the game object and organizes them into a list that can be sent to the planner. In terms of it's goals, it currently has world state goals that I manually add in within the editor that gets sent to the planner. This means for the most part the class is complete, other than adding in functions that allow it to communicate with the nav mesh attached to it. 

<img width="458" height="626" alt="image" src="https://github.com/user-attachments/assets/31309e89-69d5-49c6-b56f-e7a77ffea4ba" />

> Execute Action function that requests a plan from the planner and executes it

For debugging purposes I've simply had the GOAP system activate when I input a key, but later it will need to check every frame. The GetPlan() function obtains a plan from the planner by sending it the actions available to the agent and the target world states. The planner then returns a plan in the form of a queue, which is read and executed by the ExecutePlan() function. 

<img width="436" height="157" alt="image" src="https://github.com/user-attachments/assets/1a67c336-d841-4c87-a254-ac9173f7b4e6" />
<img width="436" height="157" alt="image" src="https://github.com/user-attachments/assets/ae25aa75-677c-4065-ad48-9c05e44e490b" />

> Agent class component before and after the GOAP system has been run

### Action

<img width="443" height="278" alt="image" src="https://github.com/user-attachments/assets/3b13d538-2ea7-4a47-a5f4-bb8d0814c2df" />

> Variables for the action abstract class

Currently the Action class is working as expected. It has two important functions that return true or false based on the actions given to them. These are HasGoal(), which ensures that at least one action within the available actions has the targeted world state, and IsAchievable(), which ensures that the current action can be built off of the previous one. 

<img width="629" height="457" alt="image" src="https://github.com/user-attachments/assets/c2089971-a2a0-42dd-908c-fd80a12c9011" />

> GOAP action class functions

There are a few other functions the handle how the action behaves at the start, during, and after it is run. These can be overridden by child classes of this class and are where the actual functionality of the action will be kept. 

### World and WorldStates

WorldStates is a class that provides a cohesive format for all world states, including the global world states and the agent world states. This class also contains some useful functions I obtained for Holistic3D;s tutorial that allows me to easier add, modify, and remove world states within a WorldStates dictionary. 

<img width="380" height="636" alt="image" src="https://github.com/user-attachments/assets/8eda892e-517a-4ef9-9871-0771abc577e7" />

> GOAPWorldStates class (bottom not shown)

### Planner

The most integral part of this system was the Planner class. This class holds all the logic for creating queues that the agent can read and execute. As mentioned before, wrapping my head around all the inception involving Lists, Dictionaries and Queues was not easy, but I managed to create a planner that successfully produces plans. 

Starting with the Plan() function, this returns a queue to whatever calls it based off the GOAP actions and GOAP target world states it is provided. It starts by sorting the available actions into starting actions and regular usable actions. With GOAP, the logic occurs backwards from finish to start, and so these start actions are actually the final actions that will be executed that match the target world state. From here it the passes these actions into the next class that will add them to a queue if a complete path has been found. If there is a usable plan it will return it to whomever called for it.

<img width="675" height="581" alt="image" src="https://github.com/user-attachments/assets/6139d86e-d776-4ec5-b9bb-6dcd57f96c3c" />

> Plan() function within the GOAPPlanner class. 

Next is the OrderActions() function, which handles producing a temporary queue that the Plan function uses. How it does this is by starting at each start action and attempting to build a path from it using the Permute() function. Currently it returns the first path found, but in the future I will want it to find the most efficient path. 

<img width="533" height="292" alt="image" src="https://github.com/user-attachments/assets/d45a32a0-0e7c-44c6-875d-c5bf98d593f6" />

> OrderActions() function within the GOAPPlanner class.

Finally is the Permute() function, which is responsible for using recursion to build a queue of actions. This function works by taking in the usable actions, seeing if they connect to the previous action, and if they do then calling itself again but replacing the previous action with the new one. This creates a loop of adding actions that only stops when a connection can't be made or the actions have reached their goal (the current world states). Each time it finds a usable action it will add it to the temporary queue that gets used by the other classes. 

<img width="594" height="482" alt="image" src="https://github.com/user-attachments/assets/7cd6882b-4059-49c8-a47c-4ccdfa8c876c" />

> Permute() function within the GOAPPlanner class. 

### Current Demo

![GOAP demo](https://github.com/user-attachments/assets/2fd38cf1-0b3b-48b9-8b5e-77730fbfb271)

## Next Steps

Currently I am fairly happy with the progress I've made with the system, but I am behind schedule. The base functionality of the GOAP system took much longer than expected, mostly due to my lack of knowledge on the subject. This may cause me to scope down on how many actions I planned on implementing, but that shouldn't impact the final effectiveness of the project. In the next weeks I will be looking to optimize my planner and have actions run overtime and communicate to the planner when they have started and stopped. From there I will begin implementing the actions themselves. See you in a few weeks!










