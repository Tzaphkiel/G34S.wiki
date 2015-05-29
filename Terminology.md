* Genetic - naming:
  * **Population** : represents the group of Individuals
  * **Individual** : represents a set of Chromosomes
  * **Chromosome** : represents a particular combination of 2 Players in a specific Timeslot (i.e.: on one Court)
  * **Gene** : represents a Match
  * **Offspring** : is the product of a crossover between two selected individuals swapping their gene(s)
  * **Next generation** : it represents the stochastically altered current population
* Genetic - primary operators (*Govern a population - producing offsprings*): 
  * **Replication** : the chromosome (or Individual) is merely reproduced unchanged
  * **Crossover** : involves the mixing/mating of two chromosomes (or Individuals) by swapping a first and last part of their chromosome based on a split position
  * **Mutation** : Each gene in the chromosome is given a small chance of being changed
* Squash:
  * **Grid** : (individual) is a list of Courts showing the Matches between Players organized by Court & Timeslot
  * **Court** : a place where two Players play a Match at a specific Timeslot
  * **Timeslot** : a time span belonging to a specific Court where Players can have a Match
  * **Match** : a game between two players on a specific Court at a specific Timeslot
  * **Player** : a person participating to a Match with another Player on a specific Court at a specific Timeslot