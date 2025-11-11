# Devlog 2 - Starting Implementation

## Implementation

My goal for this week was to start implementing my own GOAP system using all the research and knowledge I've gained over the past weeks. While I knew everything about how GOAP systems work in theory, I knew that it would still pose a challenge as there are many concepts I've never used before. I started out by making a diagram of what my basic AI enemy plan should look like in hopes to help me visualize what I needed to code.  

<img width="1024" height="464" alt="image" src="https://github.com/user-attachments/assets/34595f6f-e22c-4214-ab1b-0c62ce36393d" />

> Basic plan for AI enemy

My first approach was to try to simplify my GOAP system down to it's bones. Later on I would start adding the rest of the system on top of it. This proved challenging for a few reasons. 1. GOAP systems rely on interconnected scripts that all give the main planner what it needs to give the AI a plan. Simplifying any of these scripts down will in turn leave holes in the planner. 2. Most implementation tutorials don't work on the bare minimum of each simultaneously, but rather they complete an entire script before moving on to the next. While I could blindly follow along, I wanted to ensure that I knew exactly how to implement a GOAP system on my own so I'm able to repeat it in the future.

To address these problems I came up with some short term solutions. 

<img width="361" height="140" alt="image" src="https://github.com/user-attachments/assets/0d8b7b32-3a3e-4ff1-b29e-0a74ad3f9fd2" />

