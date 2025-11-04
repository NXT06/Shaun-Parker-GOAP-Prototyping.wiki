# Creating a Custom **GOAP** AI system for Unity

I am currently developing an action-strategy game with a heavy emphasis on enemy and companion AI. Normally I would turn to using FSMs (Finite-State-Machines) to create my AI. However, after testing and implementation I learned that the pipeline for creating multiple different types of AI with different abilities and strategies took far too long.

I needed a way to make modular AIs that I could expand upon and reuse to make more. I also needed to achieve this in a reasonable time window. After researching I came across GOAP, Goal Oriented Action Planning. This was originally created by Jeff Orkin during the development of the game F.E.A.R. His goal was to make an AI system that could be created by a single AI programmer while still producing compelling and engaging AI. 

## Defining a **GOAP** AI

<img width="496" height="514" alt="image" src="https://github.com/user-attachments/assets/5e199e68-bce4-4140-8878-1913a991104a" />
