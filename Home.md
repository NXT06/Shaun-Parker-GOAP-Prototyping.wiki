# Creating a Custom **GOAP** AI system for Unity

I am currently developing an action-strategy game with a heavy emphasis on enemy and companion AI. Normally I would turn to using FSMs (Finite-State-Machines) to create my AI. However, after testing and implementation I learned that the pipeline for creating multiple different types of AI with different abilities and strategies took far too long.

I needed a way to make modular AIs that I could expand upon and reuse to make more. I also needed to achieve this in a reasonable time window. After researching I came across GOAP, Goal Oriented Action Planning. This was originally created by Jeff Orkin during the development of the game F.E.A.R. His goal was to make an AI system that could be created by a single AI programmer while still producing compelling and engaging AI. 

## Defining a **GOAP** AI

GOAP works differently than traditional AI systems in one major way: The AI creates its own path of actions. FSMs and Behavior Trees require the programmer to plan out and graph the possible path of actions a given AI can take. This can prove effective as it doesn’t take long to implement and produces results. 

<img width="496" height="514" alt="image" src="https://github.com/user-attachments/assets/5e199e68-bce4-4140-8878-1913a991104a" />

> Example of an FSM AI system within my game

However there is one major drawback to this approach, the lack of modularity. Because the paths the AI can take are hand graphed by the programmer, adding extra actions in the path or creating a new AI takes notably more time as the graphs need to be redone to accommodate for the changes. This is where GOAP surpasses these approaches. GOAP allows for the programmer to simply add actions and make the AI create its own graph at runtime. 

<img width="763" height="644" alt="image" src="https://github.com/user-attachments/assets/ee7d51e8-9e4d-4865-9f69-8998a9408890" />

> Example of the target GOAP AI system for my game

My game is planned to have over 10 different AI types, and trying to create 10 different FSMs with unique actions and paths would take too long for the time window I have. Instead I have chosen to take the journey of creating my own GOAP system to allow me to rapidly produce compelling and engaging AI. 
