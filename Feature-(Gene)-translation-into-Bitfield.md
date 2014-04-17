**Number of Court** : N

* 2 Courts can be represented by 1 bit : [x]  where x := {1|0}
* 4 Courts can be represented by a 2 bitfield : [xx] where x :={1|0}
* 2<sup>N</sup> bitfield represents N Courts, therefore: 
```javascript
numBits = ceil(log(N) / log(2))
```
This equation is valid for any feature.
**NB:** if the number of distinct elements in the feature is not a power of two, some bit combination will be invalid*

**Invalid combinations**:
Suppose we have to map 7 6 players into a bitfield, using the formula above we would get 
`ceil(2.58) = 3`, that is 

