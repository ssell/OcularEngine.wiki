When logging a warning, error, or fatal error, it should be made clear where the problem is coming from. For example, if we output:

    OcularEngine ERROR: Something bad happened

It is nice to know that something bad has happened, but know what is even nicer? Knowing exactly where this bad thing has happened.

To achieve this, messages of the aforementioned categories should be formatted as follows:

    Message [Class::Method @ Line]

So, for example instead of:

    OcularEngine ERROR: Failed to open file "Green.png"

We instead have:

    OcularEngine ERROR: Failed to open file "Green.png" [ResourceManager::loadUnmanagedFile @ 166]

Anything of lower severity (debug and info) do not require this metadata.