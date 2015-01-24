_[[Home|Home]]_

The things that store current state.
In the tutorial,
which models a restaurant and it's tables,
every tab for every table
is a different aggregate instance.

Each aggregate is independent
from another.
This can be HARD to do.
It forces us to completely encapsulate
a business concepts within a 
[[ConsistencyBoundary|ConsistencyBoundary]].

For the Edument team,
this is a non-negotiable design parameter:

  If you write a solution 
  where two or more aggregates 
  are transactionally coupled, 
  you have not understood aggregates [EDU1].

So, how do you do things like
ensure a new user
enters a unique name?
(Assuming the aggregate
boundary is the User.)
You can either 
create a ReadModel
that the client reads
to validate the user name
or create a Saga that
flags and inactivates
accounts that were created
with a duplicate name,
thus ensuring eventual consistency.

That is hard to swallow.
What if someone created an account, 
and logged some comments.
Now, you inactivate the account
and delete the comments?
The read model for the client
seems like a much better idea.

The Edument [EDU1] has other examples
of the practical implications of aggregates;
for example, 
verifying that the customer id
on an order 
is valid (eventually!).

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


[EDU1] Edument (n.d.) CQRS Frequently Asked Questions: Aggregates.  Retrieved from http://cqrs.nu/Faq/aggregates.

[HAYW] Haywood, Dan (Winter, 2009). Introduction to Domain Driven Design. Methods & Tools. Retrieved from 
http://www.methodsandtools.com/archive/archive.php?id=97

