# Devlog 1 - Research and Planning

## Research

While I have a deep understanding of how GOAP systems function in theory, I wanted to gain a better understanding of how they can be implemented effectively. Before experimenting, I watched tutorials and read through forums to learn what methods are best suited for GOAP systems. An in-depth course I found was made by _Holistic3D_, who covers the theory and implementation behind GOAP. 

<img width="541" height="300" alt="image" src="https://github.com/user-attachments/assets/2dabcd4a-4cdd-46fa-962e-a9d375b8113f" />

> https://www.youtube.com/watch?v=3zXR64-B7cc&list=PLi-ukGVOag_1DCBZG1rRg_SpiyI6I5Qcr

After following along I learned some useful techniques I hadn't utilized before. 

### Composition (Abstract Classes)

Previously I had only used inheritance to make child classes who share the functionality of a single parent class. This proved successful, but was also not as organized as I would have preferred and led to me constantly reopening the parent class to make the child classes work with it. In _Holistic3D's_ course they used composition instead to make base classes that other classes would derive from. For example, the each action an enemy can take would be derived from an abstract "action" class. After more research it became clear that abstract classes are best used when modularity and flexibility are required, which is exactly the case for a GOAP system. 

### Queues

_Holistic3D's_ course also utilized Queues, which are collections of objects that can be lined up and executed in order, removing the first object in the Queue each pass through. In the course this was used in the "planner" class, specifically to collect and line up the actions that the AI should take in order. This immediately stuck out to me as this seems vital to having the AI plan it's path. After some more research into Queues I found that their main functionality revolves around the function of **Enqueue()** and **Dequeue()**. Enqueuing adds a variable to the back of the queue, while dequeing removes the first variable from the queue and can be stored elsewhere. Both of these will be integral to adding and removing actions in the AI's action path. 

<img width="910" height="457" alt="image" src="https://github.com/user-attachments/assets/4da9af2d-00f3-47a4-ad52-d566fb3faf56" />

> Diagram of Queue functionality

## Planning

My next steps where to begin planning out the scale and requirements I need for my ideal GOAP system. When using GOAP it's best to work backwards, finding what the end result should be and working backwards. My first step would be to plan out each AI type I want to have within my game. While I plan on having 10 unique AI types, some will be variants of others. For the purposes of planning I have grouped my AI into 5 groups. From here I stated the world state the AI will try to achieve. Then the rest involves the actions available to the AI to allow it to achieve said world state. 

<img width="925" height="687" alt="image" src="https://github.com/user-attachments/assets/c78edc06-beed-4df7-bcb6-0ee99cdfba36" />

> A diagram of the planned AI types and their assigned world states and actions

## Conclusion

After researching and planning out my GOAP system, I am much more confident to start building my own. By next week I hope to have tested out utilizing Queues to order actions and begin writing my planner class that will construct plans based of placeholder world states and actions. I will likely continue to research as I this project evolves. See you in next week's post! 



