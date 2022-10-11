This release will contain the following.


### New features
* _Incremental builds_ for code analysis and Fortran compilation.
   * When you rebuild, previously created artefacts are reused.
* _Prebuilds_
   * Share incremental build artefacts between users.
   * A new build step to grab prebuilds. They can also be copied manually.
   *  See _tbd_.


### Other developments
* Fortran call analysis
   * Fab will now detect Fortran dependencies from CALL statements, not just USE statements.
   * Can greatly reduce use of the `unreferenced_deps` argument to the
     :class:`~fab.steps.analyse.Analyse` step.
* [Busby style metrics](https://www.osti.gov/biblio/1393322) for visualising single-file bottlenecks.
* Two-stage compilation.
   * A potential optimisation to deal with single-file bottlenecks, as described in
     [Busby](https://www.osti.gov/biblio/1393322).
* Improved documentation.
* Improved confidence through testing.


### Limitations
* Fortran call analysis doesn't detect calls on a single-line if statement.
   * Undetected dependencies can be added manually using the `unreferenced_deps` argument to the
     :class:`~fab.steps.analyse.Analyse` step.
