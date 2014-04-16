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