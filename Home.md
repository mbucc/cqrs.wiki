While trying to learn about command-query responsibility separation,
I found the tutorial on http://cqrs.nu
to be the best resource for learning.

This wiki contains some of my notes
made while reading through
that tutorial.

The concepts covered
in that tutorial include: 

* [[Event|Event]] - the verbs
* [[Command|Command]] - requests that emit events
* [[CommandHandler|CommandHandler]] - receives a command and returns a result
* [[Error|Error]] -  reasons why a command is rejected
* [[Aggregate|Aggregate]] - noun, ideally contained within a [[ConsistencyBoundary|ConsistencyBoundary]]
* [[BusinessInvariant|BusinessInvariant]] - business rules
* [[ReadModel|ReadModel]] - the queries


----
Dumping ground for relevant projects links:

* Simple CQRS example. https://github.com/gregoryyoung/m-r
* The open-source, functional database with Complex Event Processing in JavaScript.  https://github.com/EventStore/EventStore
* A Few Words on GUIDs. http://blog.stephencleary.com/2010/11/few-words-on-guids.html.  V4, 122 bits of randomness, 326 million billion --> 1% chance of collision.  NOTE: depends on quality of random number generator.  Based on Theo de Raadt's statements about Microsoft being at the forefront of "mitigations", I expect theirs is good.
* Probability of duplicate GUID.  http://math.stackexchange.com/questions/33610/probability-of-duplicate-guid. The math of computing probability of a GUID collision