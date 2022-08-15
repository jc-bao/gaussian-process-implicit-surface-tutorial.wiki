# :eye_speech_bubble:  Overview

Our 3D reconstruction pipeline takes point clouds as input and generates the next sampling point to maximize the probability of inserting an object into a hole. 

# :soap:  Demostrations

## :1234:  1 Dimension Case
* Object shape description: 2 points' position by two independent Gaussian distributions. 
* How to determine the next sampling point? Bayesian Optimization
  * Surrogate function: object {left, right} side -> Their distance to the hole
  * Acquisition function: Variance only. 
* How to get the object's inserting position?
  * Distance to move to make sure the object's {left, right} side has the same distance to the centre. 
  * 

## 2 Dimensions Case

* Object shape description: $r = f(\theta)$ 
* How to determine the next sampling point? Bayesian Optimization
  * Surrogate function: object orientation -> - minimum distance to the boundary. 
    * Details: object model -> Distance Model (Get left and Right of it separately. Matching their expectation of minimum distance to edge. In this way, the mean of left/right/minimum distance distribution should be the same.) -> Minimum Distance Distribution
  * Acquisition function: EI or UCB. (This will only return the best orientation, we still need to get the best position to sample under that orientation. This can be acquired by minimising the distance model.)
* How to get the object's inserting position?
  * From distance distribution under different object orientations: we get object orientation
  * From distance distribution in different object positions: we get the next sampling point
  * From matching distance to two hole sides: we get the object transition to the centre. 
* Limitations: not consider the uncertain angle, only consider the uncertain radius. 

## 3 Dimensions Case

* Object shape description: $r = f(\theta, \phi)$
* Why this case is sightly different from 2D?
  * A: In the 2D model we only need to decide which point to sense. In this case, we need to sense the contour of a section. 
* How to determine object orientation? Bayesian Optimization
  * Surrogate function: Object model -> Minimum Distance of that section passing a hole (This part can be tricky. Because we need to choose a desired transition distance for the whole object. This can be calculated by maximize the expected distance of object to the hole. First get the minimum distance of that section, then get the miminum distance of all sections ) -> Minimum Distance Distribution 
    * Details: object model -> Distance Model (Get left and Right of it separately. Matching their expectation of minimum distance to edge. In this way, the mean of left/right/minimum distance distribution should be the same.) -> Minimum Distance Distribution. 
  * Acquisition function: EI or UCB. (This will only return the best orientation, we still need to get the best position to sample under that orientation. This can be acquired by minimising the distance model.)
  * How to get the object's inserting position?
    * From distance distribution under different object orientations: we get object orientation
    * From distance distribution in different object sections: we get the next sampling section

# :no_entry_sign:  Limitations