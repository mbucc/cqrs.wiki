_[[Home|Home]]_

Requests that can be accepted or rejected. 
A request emits zero or more events.

Like [[Event|Event]]s,
they are the verbs in your system.
They model what the user
considers to be an operation;
for example, OrderDrink.

Typically written with active voice; for example,
* ViewPage
* AddComment
* GiveFeedback
* UpdateSiteFunctionality

Sometimes there is a one-to-one relationship 
between a command and event, 
and the names are similar.

Note that when handling commands,
they should only need the data
in the command
and in the [[Aggregate|Aggregate]] instance
that is associated with the command.

The Edument FAQ specifies that
every Command should only have one [[Aggregate|Aggregate]];
see http://cqrs.nu/Faq/command-handlers.