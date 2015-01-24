_[[Home|Home]]_

Every software system
has a set of rules
it must follow.
Those rules come from
whatever problem the
software aims to solve.
For example, 

1. an order needs 
at least one customer 
and one product.
2. you can only sell 100 tickets
because that is the capacity 
of your concert hall.

To guarantee
that rules are kept,
you need
a consistent set of data.
For example,

1. when deciding if an order is
valid, one phone center person needs
to have the info on the customer on
the order and the products on the order.
2. an easy way to ensure you don't oversell
the hall is to only have
one person selling tickets at a time.

People sometimes use the word "transactional"
in place of "consistent" 
but the meaning is the same:

> in order to guarantee your rule is kept,
> you need a set of data that
> is protected from other people changing it 
> while you are working on it [SMTH].

An aggregate is the combination 
of your rule (or rules)
and the data required to guarantee
they are kept.

### That's crazy talk!

> **Question:**
>
> How can I verify that a customer ID 
> really exists when I place an order?
>
> **Answer:**
>
> Assuming customer and order are aggregates here, 
> it's clear that the order aggregate 
> cannot really validate this, 
> since that would mean 
> reaching out of the aggregate [EDU1].

Whaaaat?

Each aggregate is responsible 
for it's rules,
has the data it needs,
and is separate from other aggregates.

We are all used to 
a much longer chain
of synchronous execution [DAHN, 16' 40"], 
where in addition to verifying the customer id,
we might:

* check coupon entered
* check loyalty points
* check shipping options
* check inventory
* make sure charge goes through
* let customer know order was successful
* send pick ticket to warehouse

Using aggregates forces you 
to consider if you really need 
your core business logic 
to be a big monolithic pile
of synchronous (coupled) logic [DAHN @ 22'].

For example,
the shipping logic
is already asynchronous.
Nobody waits
until the order has shipped
before telling the customer
that their order was a success.

But can billing be pulled out?
What if the order is from a regular customer
that placed an order yesterday
using the same credit card ...
do you need to verify the credit card [DAHN @ 19'20"]?

### I really need a snowblower.

This winter I decided
buy a snowblower.
I had been paying someone
to plow our driveway,
but they never cleared the snow
well from the front of the garage,
often plowed up the grass
on the edge of the driveway,
and I never knew when
they would arrive
to do the work.

I settled on a Toro single-stage.
The local Toro dealer was out,
and could not get any more 
of the model I wanted this winter.
The snow in Buffalo and Colorado
had made demand higher than expected
and Toro was already retooling
their factories for
next season's lawn mowers.

So,
given that I want to buy an item 
that I know is in short supply,
how could I design an asynchronous system
that assured me of delivery?

Well,
I can easily imagine
a read model that stores
current inventory levels
in-memory (and is optimized for fast lookups)
and a Javascript control that
queries that read model in the UI.
Every time an order is accepted,
it fires an event for each item ordered
and the read model updates itself.

But still we have a potential race;
two people could be ordering the same
item at the same time,
and there is only one left.
But you have this race
in the synchronous model too!

I think actually
it is better to accept both orders.
Then you can apply business logic
to decide which order wins,
and notify the "losing" order
via email, text or phone call.
This approach gives you the ability
to accept and save both orders,
and also to run as complex business logic
in picking who to bill;
for example, maybe you want
to give preference to a loyal customer.


### Why all the hassle?

The main win from splitting 
the application logic on aggregate boundaries
is that it reduces complexity: 
instead of core business logic where everything
is synchronous (coupled), 
splitting things into asynchronous pieces
that can be made eventually consistent
can reduce complexity [DAHN, @ 22'].
Instead of thinking
about every entity in the system,
we only think about the aggregates [HAYW].



----

[DAHN] Dahan, Udi (March 27, 2014) Loosely-Coupled Orchestration with Messaging.  
Retrieved from https://skillsmatter.com/skillscasts/5090-loosely-coupled-orchestration-with-messaging.

[EDU1] Edument (n.d.) Aggregates FAQ.  Retrieved from http://cqrs.nu/Faq/aggregates.

[HAYW] Haywood, Dan (Winter, 2009). Introduction to Domain Driven Design. Methods & Tools. Retrieved from 
http://www.methodsandtools.com/archive/archive.php?id=97.

[SMTH] Smith, Dynal (April 7, 2013) Choosing Aggregate Boundaries – Consistency.  Retrieved from http://geekswithblogs.net/Optikal/archive/2013/04/07/152643.aspx.