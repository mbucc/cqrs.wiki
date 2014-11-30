I took a lot of notes on this concept
because it seemed like this 
is where the "art" is involved.

The concept is simple though: draw a line
around the data you need
to ensure a business rule is met.

For example, if you were writing software
to model a poker game,
and you need to tell players apart,
then the player names must be unique.
So, the boundary must be around
the set of all players
that participate
(whether or not they are playing
this Wednesday night).

Another rule
is that the total pay-out for a game
must equal the total pay-in.
In this case,
the line is drawn around a specific game.

http://geekswithblogs.net/Optikal/archive/2013/04/07/152643.aspx

        Consistency is being able to guarantee that a given set of
        data is all from a specific identical point in time; for
        example, in a poker league:

                - Total value of unpaid orders for a customer must
                  not exceed that customers’ credit limit

                - For a completed poker game, total pay-in must
                  equal total pay-out

                - Username must be unique

                - There can be only one poker game results for each
                  week (weekly league)

        Generally, consistency implies locking.  For example, to
        ensure that unpaid orders < credit limit, you need to a
        consistent set of all unpaid orders, the credit limit, and
        a way to acquire some kind of lock on that data.

        A common locking strategy is to version the data and make
        sure the version you are overwriting is the same as the
        version you updated in memory.  If not, raise an error.
        This is optimistic locking.


http://cqrs.nu/tutorial/cs/05-other-matters

        Another approach to handling  concurrency collisions  is
        to retry instead of throwing an exception.  Since command
        handlers only look at the aggregate's fields and the incoming
        command, they are pure. This means trying the command again
        with the updated aggregate is harmless.


http://geekswithblogs.net/Optikal/archive/2013/04/15/152692.aspx

        We have two competing desires, larger aggregates give us
        flexibility for enforcing invariants, smaller aggregates
        give us less chance of concurrency exceptions.

        What I try to do is choose aggregate boundaries such that
        most of my system’s invariants will not have to span
        aggregates, but also try to choose them such that there is
        a small likelihood that multiple users will be simultaneously
        updating the same aggregate.  Ultimately this all comes
        down to examining your business domain, and expected usage
        patterns of your application in order to make the best
        decision here.

http://geekswithblogs.net/Optikal/archive/2013/05/05/152869.aspx

        Rather than trying to eliminate the race condition (via
        locking), try to minimize it by doing the check at the last
        possible moment, then put in place a mechanism to detect
        when the race condition has been violated and react
        appropriately.  In a lot of cases the “react” portion is
        sending an email to a human to investigate.

        When using an architecture that uses “Domain Events” you
        can create what some people call a “Saga” (although not an
        entirely accurate term).  In this case you would create a
        Saga for each cross-aggregate invariant you wish to enforce,
        and have it subscribe to the appropriate events to detect
        when the invariant has been violated.  Then take the
        appropriate actions (e.g. send an email to notify somebody,
        or possibly execute compensating actions).

_[[Home|Home]]_