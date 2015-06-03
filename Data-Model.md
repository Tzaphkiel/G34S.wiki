# Data model
## Domain
```javascript
var player = {
  name: "Tzaphkiel",
  level: 0,
  preferedTS: "EARLY",
  preferedOponents: ["", ""],
  numberOfGames: 3,
  NumberOfChalenge: 1
};

var court = {
  name: "One",
  numberTimeSlot: 3,
  startingTime: "8:00"
};

```
## Genetics
```javascript
var population = [Individual, ...];
var individual = [chromosome, ...];
var chromosome = [gene, ...];
var gene = [1, 0, 1, 1, 1, 0, 1];
```