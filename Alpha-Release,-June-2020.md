This release of fab includes:
* preprocess, compile, link
* dependency analysis
   * sub tree extraction
   * multiple executables per run
* source filtering
* per-file flags
* custom build steps
* metrics
* config as code
* sensible defaults - minimal user burden

This release of fab does not yet include:
* incremental builds
* zero config
   * root symbol identification

This release of Fab has built the following projects on the VDI with gfortran:
* JULES 6.2 & 6.3
* GCOM 7.5 & 7.6
* UM 12.1 & 12.2
* LFRic subprojects
   * gungho
   * meshtools
   * atm
