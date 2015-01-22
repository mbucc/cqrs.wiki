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
is used in domain driven design [HAYW].
An aggregate root contains 
just enough mutable state
that it can guarantee 
a business rule or rules are kept;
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
one Aggregate root [HAYW].

Introduction to Domain Driven Design, Winter 2009, Dan Haywood http://www.methodsandtools.com/archive/archive.php?id=97

[HAYW] Haywood, Dan (Winter, 2009). Introduction to Domain Driven Design. Methods & Tools. Retrieved from 
http://www.methodsandtools.com/archive/archive.php?id=97

