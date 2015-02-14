## Overview

Encapsulation and moddability are two important concepts when designing an API. We want to allow for the ability to easily add new features with minimal, or even no, impact on any existing systems. A popular technique is to create a manager style class which other classes register with.

This is effective and allows for other authors to easily add new functionality. Unfortunately naive implementations force the new author to manually register and expose the new class to the manager. This may be acceptable if said author has full source-code access, but what if they are working with a library? They then have no way of extending the functionality available. This can cause APIs to stagnate and see fewer users, and no one wants to see all of their hard work go unused.

So what is the solution? Self-registering classes. These automatically register themselves with the manager object, and the best part is that the manager does not need to have any knowledge of the registrant. 

## Design

...

## Implementation