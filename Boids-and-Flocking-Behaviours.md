One of the early papers on flocking behaviours is Reynold's paper which looks at simulating bird flocking behaviours using boids.  Other methods have been tried previously to simulate bird flocking but these can involve scripting each individual boid which can be complex as each boid needs to have physics and knowledge of other boids to interact with them correctly. 

Reynolds boid model uses a generalization of the particle system model proposed by Reeves. Particle systems simulate dynamic objects using multiple particles.  Reynold's uses a similar system replacing particles with sub-objects or boids.

There are three rules boids need to follow to simulate a flock. These rules are alignment with other boids in the flock, cohesion with the flock and separation from other boids.

A potential issue with Reynolds model is that it was developed in 1987. In Reynold's model the boids follow the three rules and that determines their behaviour. The behaviour, in this model, is the boids direction and velocity. 
In comparison, a more recent model is Jiang et al's. They propose a similar model for multi-agents \cite{Jiang08}. In this model there are still rules for the agents to follow. However, the agents have a hierarchy or dominance that gives them different synchronizations. Each agent has a local perception of nearby agents and it's behaviour is influenced by the social ranks of the surrounding agents. This is called diffusion as each multi-object begins with it's own before that is altered as time passes. 

### References:
[Reynolds - Flocks, herds and schools: A distributed behavioral model](http://dl.acm.org/citation.cfm?id=37406)  
[Reeves - Particle Systems—a Technique for Modeling a Class of Fuzzy Objects](http://dl.acm.org/citation.cfm?id=357320)  
Amkraut - Motion studies for a work in progress entitled `Eurnythmy'  
[Birt - Evolving Boids: Incorporating Machine Learning into Artificial Life](http://dl.acm.org/citation.cfm?id=771908)

* [[Home]]