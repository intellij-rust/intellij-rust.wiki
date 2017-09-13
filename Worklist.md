This page contains a short-term worklist for IntelliJ-Rust contributors


@matklad:
* kill org.assertj:assertj-core:3.2.0
* Investigate CLion/Cargo deadlock (on windows(?))
* Fix all compilation warnings

@vlad20012:
* Experiment with type checking
* Write some issues
* Make the truly ultimate type inference
  * Fix deref-coerced method receiver substitution
  * Rewrite ImplLookup
* (a little bit later) Start implementing macros

@kumbayo:
* Primitive resolving improvements e.g. primitive::method()
* Show extern elements in the Structure view
* Immediately update the Structure view on text/code structure changes
* Type parameters in paths e.g. Vec<u32>::new();

@farodin91:
* Autocomplete self parameter correct https://github.com/intellij-rust/intellij-rust/pull/1967
* Start working on test support for example java (Pre work on rustc need to be done)
* Extend StatementUpDownMover and unify tests

@mkaput:
* Lurking around and yelling on typos and bad formatting in PRs