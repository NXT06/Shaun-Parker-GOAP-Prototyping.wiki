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

## Results

After many hours of implementation, it's clear to say that the logic behind a GOAP system is no walk in the park. While the Agent and Action classes didn't take too much time to implement, the real challenge came with trying to solve the logic behind the Planner. While I have gotten all these classes functioning to a decent degree, more work on the planner will need to occur in the following week.

### Agent

<img width="626" height="290" alt="image" src="https://github.com/user-attachments/assets/24ea0f6e-bd67-478c-8170-60d2b178d7d8" />

> Temporary variables for the Agent class

Currently the Agent class successfully obtains actions attached to the game object and organizes them into a list that can be sent to the planner. In terms of it's goals, for the purpose of testing I've simply made it's goal state "test". Meaning that any action that causes the state of "test" will complete the goal. 

<img width="577" height="390" alt="image" src="https://github.com/user-attachments/assets/e642900b-e200-47e3-b7b1-e1dd8ca7bb0d" />

> Execute Action function that requests a plan from the planner and executes it

For debugging purposes I've simply had the GOAP system activate when I input a key, but later it will need to check every frame. The Execute Action function simply checks if the agent has a plan and retrieves one from the planner if it doesn't by sending over actions and goals. It the executes the plan that is in the form of a queue. 

<img width="436" height="157" alt="image" src="https://github.com/user-attachments/assets/1a67c336-d841-4c87-a254-ac9173f7b4e6" />
<img width="436" height="157" alt="image" src="https://github.com/user-attachments/assets/ae25aa75-677c-4065-ad48-9c05e44e490b" />

> Agent class component before and after the GOAP system has been run

### Action

<img width="443" height="278" alt="image" src="https://github.com/user-attachments/assets/3b13d538-2ea7-4a47-a5f4-bb8d0814c2df" />

> Variables for the action abstract class

Currently the Action class is working as expected. 









