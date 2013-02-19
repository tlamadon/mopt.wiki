# Overview

One of the main component is the algorithm that determines the next parameter value to compute the model at. 

# objective function

The input argument of the objective function is `p`, a list of parameter values. This contains both the parameter that estimated and all other important parameters like grid sizes, calibrated parameters, etc...

It should return a list `res` with the following elements:
 - `p` : the list of parameters stored back
 - `value` : the objective value of the function evaluated at `p`
 - `sim.moments` : a data.table of the simulated moments with a column `name` and a column `value`.
 - `infos` : a list of additional information that could be relevant.
 - `time` : time spent in the function evaluation

# Algo interface

an algo takes the following arguments:

 - `chains` :this is a data.table that contains information about past evaluations. Each row is an evaluations. Important columns of that table are:
   - `i` the chain id
   - `n` the evaluation number
   - `p.*` are parameter values
   - `m.*` are moment values
   - `d.*` are additional informations like convergence
   - `value` the objective value 
 - `last` : a integer that indicates the value of the last evaluation
 - `opts` : a list of configuration paramaters for the algorithm
 - `params`: a data.table of the parameters to sample with bounds
 - `priv` : a list that stores the internal state of the list. This will facilitate the interuption and restarting of a given algorithm.


 


