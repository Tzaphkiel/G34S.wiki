* Match fitness
  * if the players are meant to play together
  * if the time corresponds to demands
* Population / Grid fitness
  * if the matches do not overlap
  * if the courts are filled properly without gaps


NB: *The scoring starts at zero (0) and increases by one times the weight of the feature (Gene).*

**Fitness calculations for a Match:**
* +1*W_OPPONENT : player one wants to play with player two (preferred opponents)
* +1*W_OPPONENT : player two wants to play with player one (preferred opponents)
* +1 : extra point if both players want to play each other (ATT: both players must be different)!

**Fitness calculations for a Grid:**