Distributed Systems

(Tom Easterbrook) https://s2.ist.psu.edu/paper/ddos-chap-gu-june-07.pdf - this paper talks about methods of defence against Ddos which we could look at for our own server.
Defences Using Puzzle is one that I looked at it gets the client to solve a puzzle when the client sends a request. Similar to how services ask you to prove you are not a robot by drawing the circle with the cursor. DO you think this is effective?

Comments:
(Dean Harland) Do you think we would need to have this type of authentication on the server?

(Thomas Easterbrook) I think it is a bit much for a small scale game for school children but some form of authentication should be used or though I dont know which.

(Maddie) [This paper](http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/abstract/document/869381/) talks about using puzzles as well. It mentions two types, the first one involves the attacking computer solving a problem. This makes it devote some computational power to solving the problem so it can't make as many connection requests it doesn't stop the DDoS but it bottlenecks it a bit. Also it's only effective against DDoS's using connection protocols. The second is the Turing test defense where a question has to be answered by a human for the connection to be established.

(Dean Harland)  [Anitspam](https://cseweb.ucsd.edu/~apitsill/papers/ndss10.pdf) I was looking at ways to stop botnets from disurpting servers and such and came along this interesting paper which like its name is about fighting spam with itself. Using a controlled enviroment they can have the botnet spam while they monitor it and then instantly create the needed template to counter it.

(Alastair Rayner) [Evaluation of DDoS Threat](http://ieeexplore.ieee.org/document/7778599/) This paper gives a good overall information about DDoS attacks and the way in which it affects networks. It goes into depth about simulating DDoS attacks and reviewing how it affects the different layers in the OSI/TCP-IP stack. It also reviews how different network topologies are effected by DDoS.
[This paper](http://ieeexplore.ieee.org/document/7727096/) Goes into more detail about they different types of DDoS attacks, for example; Denial of sleep attack and UDP flood attack. It also goes into depth about detection and mitigation of a few of the DDoS attacks.

(Thomas Easterbrook) 
Do you think simulating Ddos attacks could be used to prevent them. Looking at simulated Ddos attack and then comparing it to future attacks?

(Alastair Rayner) Yeah the paper details how the DDoS effects the different layers, so knowing where the point of weaknesses are that can help prevent against future attacks.

* [[Home]]