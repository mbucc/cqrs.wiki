_[[Home|Home]]_

The things that store current state.
In the tutorial,
which models a restaurant and it's tables,
every tab for every table
is a different aggregate instance.

Each aggregate is independent
from another.
This can be HARD to do.
It forces us to identify
separate business concepts
and split them on a 
[[ConsistencyBoundary|ConsistencyBoundary]].

The term aggregate root
comes from domain driven design.
It is created in a way
that is can ensure 
business rules are met;
for example, 
an OrderItem cannot be updated
after the Order has shipped.

Another idea is to reduce complexity;
objects inside an aggregate root
cannot be "seen" by objects 
outside of the aggregate root.

Cross-aggregate invariants
(for example, you can't Order a Product
that is out of stock) cannot
be guaranteed within
one Aggregate root.
http://www.methodsandtools.com/archive/archive.php?id=97p2

