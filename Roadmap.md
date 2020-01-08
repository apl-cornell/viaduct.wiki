Welcome to the viaduct wiki!
To do:

* Refactor surface language
  * distinguish syntactically between pre- and post-ANF nodes
  * functions
  * generic wrapper to add locations (e.g. for variables, assignables, temporaries)
  * higher-order functions (using something like defunctionalization?)
  * label parameters (generics)
  * custom datatypes
  * availability labels
* Unify protocols and processes (?)
* Move syntactic constraints to cost model
  * model impossible protocols as having infinite cost
* Keep metadata (`isLoopGuard`, etc) in a context object updated by a visitor during protocol selection
  * remove metadata from AST nodes
* Remove PDG; protocol selection is over assignables (storage) and temporaries (computation)
* Viaduct runtime
  * networking layer
  * interface to add new protocol runtimes