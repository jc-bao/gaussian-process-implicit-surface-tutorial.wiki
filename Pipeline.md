# :eye_speech_bubble:  Overview

Our 3D reconstruction pipeline takes point clouds as input and generates the next sampling point to maximize the probability of inserting an object into a hole. 

# :soap:  Demostrations

## 1 Dimension Case
* Object shape description: 2 points' position by two independent Gaussian distributions. 
* How to determine the next sampling point? Bayesian Optimization
  * Surrogate function: object {left, right} side -> Their distance to the hole
  * Acquisition function: Variance only. 
* How to get the object's inserting position?
  * Distance to move to make sure the object's {left, right} side has the same distance to the centre. 

## 2 Dimensions Case

* Object shape description: $r = f(\theta)$ 
* How to determine the next sampling point? Bayesian Optimization
  * Surrogate function: object orientation -> - minimum distance to the boundary. 
    * Details: object model -> 
  * Acquisition function: EI or UCB. 
* Limitations: not consider the uncertain angle, only consider the uncertain radius. 

# :no_entry_sign:  Limitations