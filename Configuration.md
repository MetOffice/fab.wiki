# Configuring Fab

There are 3 broad potential approaches to configuration characterised by their complexity and control.

In the middle of this spread is an approach like that currently used by FCM. That is, a configuration file which allows most things a user could reasonably want to achieve to be specified within an simple syntax.

If more control is needed then we envisage Fab being used as a library allowing the user to create their own bespoke build system. The cost of all the additional control is much greater complexity.

At the opposite end is the "zero configuration" approach where the tool builds whatever it is able from the current directory tree. This has the ultimate in simple interfaces but would be limited in what it is able to achieve. Still it should be enough for a lot experimental programming jobs.

## Requirements

Zero configuration mode has no explicit configuration and so imposes no requirements. Likewise library mode defers configuration to its host program. In which case only the intermediate mode imposes requirements for configuration.

- Configuration exists as a hierarchy: Site, Project and Path. Options held lower in the hierarchy override those from higher up.
  - Site configuration is held in a known location and effects all instances of Fab running in that site.
  - Project configuration is held in a project's source tree and effects builds of that project.
  - Path configuration is also held in a project's source tree but effects only specific sub-trees.
- Each task type (compiler, source processor, etc) will require its own unique paramters.

## Analysis

The requirements suggest multiple axes on which this problem may be considered.

Options might be grouped per task type. This means that, for instance, all the arguments for the Fortran compiler will be held in one place. However this implies that all the options for a single file will not be together. e.g. Options for the C preprocessor in one group and for the C compiler of the same file, a different group.
