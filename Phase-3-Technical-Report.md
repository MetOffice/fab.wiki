There were three pieces of work to be tackled during this phase, one for each developer.

## Building Simple C Applications

One of the reasons for tackling this was to shake out any bad assumptions made when developing support for simple Fortran applications. And shake them it did. In spades. It turns out that while our basic queue concept was correct we were queueing the wrong thing. Rather than queueing tasks we should have been queueing artefacts.

The bulk of this work, therefore, was in turning the software inside out. Tidying up of a lot of other rough patches of the previous implementation have fallen out of this reworking which is all to the good.

## Proper Configuration System

The goal here was to replace the ever ballooning list of command-line arguments with some species of configuration file.

## Simple Source Tree Extraction Tool

A function which is often required prior to building but which is not part of the build tool itself is generating a consolidated source tree. A start was to be made in supporting this requirement with a new tool. The requirements for this phase were to provide basic extraction from a Subversion repository and prove flexibility in supporting other sources of source.

The first requirement has been fulfilled although there will likely be some further enhancements and finessing required in the future.

The second requirement was fulfilled by implementing a simple export from a Git repository. This is a little more difficult due to the assumptions of how a repository will be used bound up in Git. In particular this implementation does not yet support branches, it will only export the "master" branch. However it does demonstrate the flexibility sought.

## Project Administration

In addition to the phase goals we have continued to evolve our coding standards and project processes.
