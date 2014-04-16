# Terminology
* Genetic:
  * **Population** : represents the group of individuals
  * **Individuals** : represents the Grids - they are sometimes called Genomes
  * **Genes** : represents the matches - They are subject to mutations and can crossed-over with another Gene
  * **Offspring** : product of a cross-over between two selected individuals swapping Genes in their Genome
* Squash:
  * **Match** : a game between two players
  * **Grid** : a list of Match organized by Court and Time
  * **Court** : a place to play a match that has Time slots
  * **Time-slot** : a time span of a specific Court where players can have a Match

# Fitness calculation
* Match fitness
  * if the players are meant to play together
  * if the time corresponds to demands
* Population / Grid fitness
  * if the matches do not overlap
  * if the courts are filled properly without gaps

# Inputs
## court configurations
```javascript
# court names separated by comma
courts.names=5,6,7,8
# starting time in min from midnight
courts.startingTime=1200
# timeslot size in minute
courts.timeslot.size=20
# timeslot count
courts.timeslot.count=6
```
## Player configuration sample
```javascript
# players names
players=Sebs,Marco,Christophe,Frank,Miha

# group of "player.<playerName> properties (games & opponents)
player.Sebs.oponents=Marco,Christophe
player.Sebs.games=3

player.Christophe.oponents=Sebs
player.Christophe.games=3

player.Marco.oponents=
player.Marco.games=2

player.Frank.oponents=
player.Frank.games=3

player.Miha.oponents=
player.Miha.games=2
```

# Output
## As a list
```
Court 1
	- Court 1 @20:00 x1: [Leroy Sébastien, Spooner Oscar]
	- Court 1 @20:00 x1: [Spooner Magdalena, Sylvain]
	- Court 1 @20:00 x1: [Leroy Sébastien, Spooner Oscar]
	- Court 1 @20:20 x1: [Leroy Sébastien, Spooner Magdalena]
	- Court 1 @20:20 x1: [Leroy Sébastien, Manssaranti Marco]
	- Court 1 @20:40 x1: [Leroy Sébastien, Leroy Sébastien]
	- Court 1 @21:00 x1: [Leroy Sébastien, Manssaranti Marco]
	- Court 1 @21:00 x1: [Leroy Sébastien, Manssaranti Marco]
	- Court 1 @21:20 x1: [Leroy Sébastien, Spooner Magdalena]
	- Court 1 @21:20 x1: [Manssaranti Marco, Spooner Magdalena]
	- Court 1 @21:40 x1: [Spooner Oscar, Leroy Sébastien]
Court 2
	- Court 2 @20:00 x1: [Manssaranti Marco, Sylvain]
	- Court 2 @20:20 x1: [Leroy Sébastien, Sylvain]
	- Court 2 @20:20 x1: [Leroy Sébastien, Spooner Oscar]
	- Court 2 @20:40 x1: [Leroy Sébastien, Spooner Oscar]
	- Court 2 @20:40 x1: [Spooner Oscar, Spooner Magdalena]
	- Court 2 @20:40 x1: [Leroy Sébastien, Sylvain]
	- Court 2 @21:00 x1: [Spooner Oscar, Sylvain]
	- Court 2 @21:00 x1: [Leroy Sébastien, Manssaranti Marco]
	- Court 2 @21:00 x1: [Manssaranti Marco, Leroy Sébastien]
	- Court 2 @21:00 x1: [Sylvain, Leroy Sébastien]
	- Court 2 @21:00 x1: [Sylvain, Spooner Magdalena]
	- Court 2 @21:20 x1: [Spooner Magdalena, Leroy Sébastien]
	- Court 2 @21:20 x1: [Leroy Sébastien, Spooner Oscar]
	- Court 2 @21:40 x1: [Sylvain, Manssaranti Marco]
```

## As a table
```
---------------|----------------------------------------|----------------------------------------|
               |                                 Court 1|                                 Court 2|
---------------|----------------------------------------|----------------------------------------|
          20:00|        [Leroy Sébastien, Spooner Oscar]|            [Manssaranti Marco, Sylvain]|
---------------|----------------------------------------|----------------------------------------|
          20:20|    [Leroy Sébastien, Manssaranti Marco]|        [Leroy Sébastien, Spooner Oscar]|
---------------|----------------------------------------|----------------------------------------|
          20:40|      [Leroy Sébastien, Leroy Sébastien]|              [Leroy Sébastien, Sylvain]|
---------------|----------------------------------------|----------------------------------------|
          21:00|    [Leroy Sébastien, Manssaranti Marco]|            [Sylvain, Spooner Magdalena]|
---------------|----------------------------------------|----------------------------------------|
          21:20|  [Manssaranti Marco, Spooner Magdalena]|        [Leroy Sébastien, Spooner Oscar]|
---------------|----------------------------------------|----------------------------------------|
          21:40|        [Spooner Oscar, Leroy Sébastien]|            [Sylvain, Manssaranti Marco]|
---------------|----------------------------------------|----------------------------------------|
```