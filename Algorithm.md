```javascript
// criterion score (end condition)
var theta = 10;
// Crossover rate
var Pco  = 0.05;
// Mutation rate
var Pmut = 0.01;
// Population size
var L = 1000;
// Chromosomes
var chromosomes = [];
initChromosomes(chromosomes);
// fitness associative array
var chromosomeByFitness;

//-- begin processing
chromosomeByFitness = {};
for (var i=0;i<chromosomes.length;i++) {
  var chromosome = chromosomes[i];
  chromosomeByFitness[chromosome] = calcFitness(chromosome);
  // rank them
  chromosomes.sort(function(c1,c2) {return chromosomeByFitness[c2]-chromosomeByFitness[c1];});

  // select two chromosomes with highest score (top 10% only)
  var c1Index=-1;
  var c2Index=-1;
  c1Index = random()*L*0.1;
  do
    c2Index = random()*L*0.1;
  while (c2Index == c1Index);

  
}
```