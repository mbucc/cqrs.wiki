The views of the data we need to present to users of the system.

Typically, the read model 
subscribes to [[Event|Event]]s
that are emitted by [[Command|Command]]s
and builds a denormalized version
of the data
that is specific to a particular view.

Somewhere I read that an INNER JOIN
is a type of read model.
With CQRS, you choose to denormalize
when the [[Event|Event]] occurs
instead of on-demand 
with an INNER JOIN.


It is not necessary to 
store the [[ReadModel|ReadModel]]s
in a different database
than the [[Aggregate|Aggregate]]s.

_[[Home|Home]]_