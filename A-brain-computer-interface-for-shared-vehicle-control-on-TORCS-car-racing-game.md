D. Kim and S. B. Cho developed an EEG-based BCI system that controls a 3D racing game simulator know as TORCS. They used a shared vehicle control system using electroencephalography (EEG) to provide faster intention cognition response than an electromyography (EMG) system. This was used because ``In the racing game or First-person shooter (FPS) games, fast intention cognition is important. In the case of racing games, in order to overtake the car ahead, the handle must be controlled quickly''[1]. The sensorimotor rhythm (SMR) method was used to construct the virtual car racing simulator. SMR is used as a command paradigm to extract EEG signals corresponding to the players right hand, left hand and both hands. Two experiments were used in this paper, one solve the EEG binary classification problem and the other was for the classification of different hand EEG signals. The BCI system used in this paper has four sections, preprocessing, feature extraction, classification, and control session as shown in figure 1.
In the pre-processing, spacial filters are used to increase the accuracy of the car driving and the high-pass filter cuts off frequency less than 0.1 Hz. Feature extraction removes redundant information and extracts all the interesting and useful information. This information then goes through a linear classification system then goes to the control session which controls the range of steering and acceleration of the car in the game. 

![Figure 1. The shared vehicle control system configuration. ](https://github.com/JonnyMarx98/comp130-journal/blob/master/TORCS_BCI.PNG)
Figure 1. The shared vehicle control system configuration. [1]
## References
[1] <http://ieeexplore.ieee.org.ezproxy.falmouth.ac.uk/stamp/stamp.jsp?arnumber=6975894>

Interesting findings, but how do the players manipulate the throttle and brake if it's only reading the player's hand inputs?

* [[Home]]