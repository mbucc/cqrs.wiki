_[[Home|Home]]_

See http://cqrs.nu/Faq/command-handlers for more details.

A command handler receives a command, tries to "apply" it, and returns either success or error.

One sequence of steps is:

1. Validate the command on its own merits.
2. Validate the command given the current state of it's aggregate.
3. If validation is successful, fire 0..n events (1 is common).
4. Persist the new events. If there's a concurrency conflict during this step, either give up, or retry things.

## Persistence

Saving events is the only place a system that splits the responsibilities of commands and queries needs to worry about concurrency.

1. event store: knows sequence # of the last event applied to the command's aggregate
2. command handler: knows the sequence # of the last event it read

If these two sequence #'s are not the same, than some other thread or process updated the aggregate.

Theoretically, since the command + aggregate hold all the required state, it should be possible to re-play the missed events from the data store and then play the new event onto the aggregate, and then retry the save. [A hard limit on the number of times the handler retries this process seems like a good idea.  -- Mark]