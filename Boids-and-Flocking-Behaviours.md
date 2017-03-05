One of the early papers on flocking behaviours is Reynold's paper which looks at simulating bird flocking behaviours using boids.  Other methods have been tried previously to simulate bird flocking but these can involve scripting each individual boid which can be complex as each boid needs to have physics and knowledge of other boids to interact with them correctly. 

Reynolds boid model uses a generalization of the particle system model proposed by Reeves. Particle systems simulate dynamic objects using multiple particles.  Reynold's uses a similar system replacing particles with sub-objects or boids.

There are three rules boids need to follow to simulate a flock. These rules are alignment with other boids in the flock, cohesion with the flock and separation from other boids.

###References:
[Reynolds - Flocks, herds and schools: A distributed behavioral model](http://dl.acm.org/citation.cfm?id=37406)  
[Reeves - Particle Systems—a Technique for Modeling a Class of Fuzzy Objects](http://dl.acm.org/citation.cfm?id=357320)  
Amkraut - Motion studies for a work in progress entitled `Eurnythmy'  
[Birt - Evolving Boids: Incorporating Machine Learning into Artificial Life](http://dl.acm.org/citation.cfm?id=771908)