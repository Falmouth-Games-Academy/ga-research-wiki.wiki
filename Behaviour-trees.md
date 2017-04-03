(Tom Easterbrook)Im looking into behaviour trees to create an animal does anyone know any good papers?

(Maddie) These two are good for the basics:
* [GDC 2005](http://www.gamasutra.com/view/feature/130663/gdc_2005_proceeding_handling_.php)
* [Managing Complexity in the Halo 2 AI](http://www.gdcvault.com/play/1020270/Managing-Complexity-in-the-Halo)  
They're a bit older now but some of the first one one behaviour trees  
   
[Mind games](http://ieeexplore.ieee.org/abstract/document/1088444/?reload=true) has a few useful bits but is a bit more about AI in general

(Tom Easterbrook) Reading this paper it talked about how NPCs controlled by a finite state machine have a pre determined number of states. It means they can only react a certain amount of ways or in a certain amount of situations. So to help create the illusion on intelligence they use randomness. I think in games this can sometimes create annoying AI that does something you dont want it to do or does something at the wrong time.

(Maddie) I've not watched it yet but there's [a GDC talk](http://www.gdcvault.com/play/1014496/Using-Randomness-in-AI-Both) on using randomness in AI that might be interesting?
Also I read that you can [use random seeds in neural networks](https://www.researchgate.net/profile/Robert_Dorsey/publication/222477189_Toward_global_optimization_of_neural_networks_A_comparison_of_the_genetic_algorithm_and_backpropagation/links/0c960516e984aa7b54000000.pdf) and there's an AI technique called a Random Forest so randomness seems to be used a lot in AI. With behaviour trees you could probably localize the randomness to one branch that way you're more likely to get a logical behaviour?

(Warwick) This is a cool one if you like evolutionary algorithms.

[Evolutionary Behavior Tree Approaches for Navigating Platform Games](http://ieeexplore.ieee.org/document/7435292/)

It develops a behaviour tree for your AI on its own. 
I think Sven one of the AI researchers also has a paper on this, but I'm not sure. does anyone know if he does? or if we were seeing cutting edge research from him in his guest lecture.

(Alastair Rayner) [This paper](http://ieeexplore.ieee.org/document/7276774/) has an interesting way of creating behavior trees for the game StarCraft it finds reoccurring action sequences done by expert players which is then used to create a behavior tree. The behavior tree was able to represent the large amount of information of the actions that the expert players performed in a compact way. 

(Thomas EAsterbrook) DO you think this would be effective in all game scenarios or do you think it would only suit one style of play if this is the style that the pro players play? If it is loong at there actions and learning from them can it adapt to scenarios given the information it knows or does it need all of the information feed to it

(thomas Easterbrook)http://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php This is is a cool blog about behaviour trees. It goes into detail about them and how they work. 

* [[Home]]