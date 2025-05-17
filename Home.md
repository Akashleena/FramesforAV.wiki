## **Weekly Logs for Frames_AV**

## 📅 04.11.2025
Discussed Master's capstone project proposal with prof 

## 📅 04.25.2025
Added Intent Recognition to frames's description
### 🧠 Notes [TODO]
- Intent Recognition is incorrect for instances in the scene and needs debugging.
- Implement TTC as safety metrics for ego vehicles.

## 📅 05.5.2025
Did high level overview of 3 papers: Road Scene Graph: A Semantic Graph-Based Scene Representation
Explainable Action Prediction through Self-Supervision on Scene Graphs, Understanding Dynamic Scenes using Graph Convolution Networks,
RS2G Paper and GraphAD paper is left to read 
### 🧠 Notes [TODO] Decided to work first on rule based scene graph generate triples and comapre either the triples or scene graph with learning based methods.

## 📅 2025-05-12
Did manual verification on [visualization slides](https://docs.google.com/presentation/d/1BKblD9P1bnG7IF75-9y6Jb4UaxCCgizoaVnwKNCEdGY/edit?usp=sharing), where Li separated the movement segments with timestamps for the ego vehicle wrote comments on them 
### 🧠 Notes [TODO] Go through [JSON timestamps](https://github.com/aiea-lab/Frame_AV/blob/main/description_instances_with_timestamps.json)

## 📅 2025-05-16
Generate rule based scene graph first version
### 🧠 Notes [TODO]losing out on edges for overlapping behaviou nodes 
[TODO Fix] Try to encode temporal sequences in edge labels