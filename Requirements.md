# Requirements

These requirements have been harvested from a number of places. Obviously a lot
are informed by our current build system: [FCM].

The bulk come from a previous project to evaluate the existing build systems
as potential replacements to [FCM]. These have been extended and clarified for
this document. Furthermore they have been separated into functional and
technical requirements, then ranked by priority.

One structural change this project intends to make is to separate out
extraction and build into separate tools. Thus separate sets of requirements
are presented here.

[fcm]: https://github.com/METOMI/FCM

This is a living document and will be updated as new requirements become
apparent and existing ones become obsolete.

## Extract System

The extraction system has the job of preparing a source tree to build. It
does this by collating source from a number of locations.

### Functional Requirements

  Items at the same level are ordered by priority. It may be desirable to
  implement an item at one level before all items below the previous item
  are complete.

  1. User interface shall be
    1. Programmable API - most suitable for complex situations
    1. Configuration file - most suitable for simple situations
    1. Zero configuration - for very simple situations
      1. If the project is presented in a certain form and does not require
         complex rules the tool shall infer what to do.
  1. A single source tree shall be synthesised from multiple sources.
    1. The resulting source tree must be suitable for the build system to
       operate on.
    1. Filename uniqueness must be preserved using a namespace scheme.
    1. It shall be possible to install the resulting tree to a remote file
       system.
  1. Extract source from a variety of repositories:
    1. Local file system
    1. Subversion VCS
      1. Repository
      1. Working copy
    1. Remote file system
    1. Git VCS
      1. Remote clone
      1. Local clone
    1. Archive files
      1. tarballs
      1. zip files
    1. Nested repositories, e.g. a tarball held by a VCS
  1. Extraction should be possible from a sub-tree within a repository.
  1. Merge several versions of the same source tree (e.g. branches held in VCS)
    1. Failure to merge automatically is an error condition.
  1. Make use of temporary storage (e.g. RAM disk) for temporary files.
  1. It should be possible to filter the incoming files based on name.
    1. Both include and exclude filters should be supported.
  1. Parallelise activity where possible. e.g. extracts from different
     locations.
  1. Operate incrementally where possible.
    1. Extract only those files which have changed since the last extract.
    1. This may be disabled for a full extract.
  1. Schedule parallel tasks such that the longest to complete on the last 
     run go first.
    1. Use arbitrary order for the first run.

### Technical Requirements

  Items are unordered, they tend to describe things which are always true.

  1. Documentation required
    1. API
    1. User interface
    1. User guide
    1. Tutorial
  1. Good test coverage
    1. Unit tests
    1. Integration tests (may not be necessary)
    1. System tests
  1. Easy to deploy using recognised standard methods: PIP/PyPi
  1. Moderate use of 3rd party libraries.
  1. Shall be implemented using Python3.
  1. The same configuration should always lead to the same source tree, given the same repositories.
  1. Sub-systems shall be modular such that they may be used in isolation by
     other tools.
    1. Shall be easy to re-use components.
  1. Support for source repositories should be modular allowing easy
     extension to support additional options.
  1. Local file systems shall include NFS mounts
  1. Remote file systems are those accessible explicitly over a network.
     e.g. SCP/rsync
  1. Network communication shall always flow to the compiling system,
     never from it. e.g. Desktop to HPC, never the other way round.
  1. Persistent data shall be compressed to reduce disc usage where it makes sense to do so.

### Possible Future Requirements

  Sorted into priority order.

  1. Extract from FTP server.
  1. Extract from HTTP server.

## Build System

The buid system's job is to take the provided source tree and produce a number
of artifacts from it, be they executable applications, libraries, documentation
or other product.

### Functional Requirements

  Items at the same level are ordered by priority. It may be desirable to
  implement an item at one level before all items below the previous item
  are complete.

  1. User interface shall be
    1. Programmable API - most suitable for complex situations
    1. Configuration file - most suitable for simple situations
    1. Zero configuration - for very simple situations
      1. If the project is presented in a certain form and does not require
         complex rules the tool shall infer what to do.
  1. Interpret source trees prior to build
    1. Automatic discovery of source files.
    1. Ability to ignore (filter out) source files based on patterns.
      1. Per tree
      1. Per product?
  1. Source files shall be uniquely identifiable.
  1. Support language standards at least as recent as:
    1. Fortran 2008
      1. Support all program units: Program, Subroutine, Function, Module
         and Submodule.
    1. C 1999
    1. C++ 2003
  1. Building is a directed acyclic graph(DAG) of tasks
    1. Graph created by dependency analysis
      1. Exclude external dependencies.
      1. Preprocessing may be required prior to analysis or it may not. Preprocessing which could generate new dependencies (e.g. #including source) will need to be done. Where it cannot inject new dependencies there is no need to perform it prior to analysis.
      1. Recognise that `bind(c)` in Fortran creates a dependency on an object
         created from a C source file.
    1. A task shall be any transformation which:
      1. Takes zero or more inputs and produces zero or more outputs.
      1. Shall include compilation, linking and various source generators
        1. PSyclone
        1. pFUnit
    1. There may be multiple versions of a task output. e.g. MPI vs. serial,
       Static vs dynamic libraries, different build options.
    1. Detect circular dependencies.
    1. Detect missing dependencies.
    1. Detect duplicate implementations, i.e. same program unit symbol with
       multiple implementations.
    1. Only source required to build the end products shall be compiled.
  1. Support the building of all or a subset of end products:
    1. Executables
      1. These may be automatically discovered from the source.
    1. Libraries
      1. Static or dynamic (or both!)
  1. Execute compiled products as part of the build, e.g. unit tests.
  1. Make use of temporary storage (e.g. RAM disc) for intermediate files.
  1. Intermediate products shall be retained to speed compilation.
    1. Object files
    1. (Fortran) Module files
    1. Intermediate libraries
    1. Generated source
  1. Only sources which have changed or things which depend on rebuilt
     intermediates should be rebuilt.
    1. This may be disabled for a full rebuild.
  1. Support build options
    1. Hierarchy of scope
      1. Global, installation wide
      1. Per Project (single build instance)
      1. Per product (executable, library)
      1. Per directory
      1. Per source file
    1. Arguments to tasks
      1. Preprocessor
        1. Include directory for C header files
      1. Compiler
        1. When migrating this document to gitHub, check the list heirarchy has worked here.
        1. Per compiler version
        1. Use directory for Fortran module files
        1. Debug
        1. Optimisation
        1. Features
          1. OpenMP
          1. OpenAcc
      1. Linker
        1. When migrating this document to gitHub, check the list heirarchy has worked here.
        1. Per linker version
        1. Directory containing built library files
        1. Directory containing external library files
        1. Debug
        1. Optimisation
  1. Parallelise for performance
    1. Preprocessing
    1. Dependency analysis
    1. Compile
  1. Support tools (e.g. profiling) which "wrap" the compiler. (e.g. proftool -profargs ifort -compargs)
  1. Build Fortran module files only in the first phase obeying dependency
     information. In the second phase build objects in parallel in any order.
  1. Store intermediate files in a compressed archive.
  1. Support cache of intermediate files to speed building.
    1. Only use cached intermediate if its prerequisites have not changed.
       i.e. source file, module file and configuration
    1. Multiple caches may be available.
  1. When dispatching tasks prefer those which took a long time in the previous
     run.
    1. Only works for parallel tasks
      1. Dependency analysis
      1. Building object files (not module files)
    1. Use arbitrary order for the first run where there is no duration data.


### Technical Requirements

  Items are unordered, they tend to describe things which are always true.

  1. Documentation required
    1. API
    1. User interface
    1. User guide
    1. Tutorial
  1. Good test coverage
    1. Unit tests
    1. Integration tests (may not be necessary)
    1. System tests
  1. Easy to deploy using recognised standard methods
    1. PIP
    1. PyPi
  1. Moderate use of 3rd party libraries.
  1. Shall be implemented using Python3.
  1. Repeatable behaviour given identical inputs.
  1. Support use against a large number of sites
    1. Each site may have many platforms
      1. Each platform may have multiple compilers
  1. Sub-systems shall be modular such that they may be used in isolation by
     other tools. e.g. Dependency analyser.
    1. Shall be easy to re-use components.
  1. It shall be easy to add support for new language source code for both
     build system developers and users.
  1. The source may be presented as multiple separate trees. i.e. sharing no
     common parent directory.
  1. Different dependency trees pertain for compilation and linking.
  1. Libraries may be intermediate as well as end-product.
  1. More than one Fortran module may appear in a single source file.
  1. When handling inclusions such as C header files or Fortran `include`,
     support must be provided for cascading inclusions.
  1. Detecting changes to source files should utilise a hash rather than "last
     write" timestamp.
  1. Products should depend on their configuration as well as their source
     and prerequisites.
  1. Dependency analysis must be extendable with new dependency relationships
     by both build system developers and users.
  1. Compile and link have different dependencies. e.g. Fortran source depends
     on module files while link requires object and library files.
  1. When producing Fortran libraries a set of module files will also be
     produced. These should be made available alongside the library.
  1. Tasks shall be implemented such that it is easy to add additional ones
     either by build system developers or users.
  1. Recently a module system similar to Fortran's was accepted into the next
     version of the C++ standard. This can not be supported immediately but
     the implementation must not prevent it in the future.
  1. Persistent data shall be stored in a compressed archive where it makes sense to do so.

### Possible Future Requirements

  Sorted into priority order.

  1. Generate code browser during build.
  1. For Fortran, only dependency module files should be considered when
     determining rebuild. A change to the object file does not affect the
     ABI.
  1. Trigger incremental rebuild from external dependencies.
  1. Integrate with IDEs.
  1. Source generation of Fortran interfaces for `extern "C"` functions and C
     header files for `bind(c)` procedures.
  1. Support use through GUIs such as Jupyter notebooks.
  1. Support for C++20 modules.
  1. Support for legacy FCM features
    1. Interface files
    1. "Depends on" comments
