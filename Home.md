# Overview

One of the main component is the algorithm that determines the next parameter value to compute the model at. 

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


