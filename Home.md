While trying to learn about command-query responsibility separation,
I found the tutorial on http://cqrs.nu
to be the best resource for learning.

This wiki contains some of my notes
made while reading through
that tutorial.

The concepts covered
in that tutorial include: 

* [[Events|Events]] - the verbs
* [[Commands|Commands]] - requests that emit events
* [[Errors|Errors]] -  reasons why a command is rejected
* [[Aggregates|Aggregates]] - noun, ideally contained within a [[ConsistencyBoundary|ConsistencyBoundary]]
* [[BusinessInvariants|BusinessInvariants]] - business rules
* [[ReadModels|ReadModels]] - the queries