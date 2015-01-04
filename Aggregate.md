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
