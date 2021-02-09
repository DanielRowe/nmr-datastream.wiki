A `DSIdentifier` is a method to identify each cow within the datastream file uniquely.

As a line number may be used multiple times between various unique animals it was vital a method was determined to keep each animal individual.

Each cow has a `Live Flag` attached to it, with '00' being the most recent through to '09' being the least recent.

A `Live Flag` will be `01` if the animal is dead.

The `DSIdentifier` is made up with the Live Flag and Line Number forming like this `00|0000`.
