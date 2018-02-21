This page contains a short-term worklist for IntelliJ-Rust contributors

[@vlad20012]:
* fix https://github.com/intellij-rust/intellij-rust/issues/1992 and https://github.com/intellij-rust/intellij-rust/issues/1897
* Investigate performance & memory usage
* Make the truly ultimate type inference
  * Enable associated type bindings (`Iterator<Item=T>`)
  * Better support trait objects
  * match -> ! (see https://github.com/intellij-rust/intellij-rust/compare/poe branch for a test)

[@kumbayo]:
* Work on navigation related to trait impls [2163](https://github.com/intellij-rust/intellij-rust/pull/2163)
* Work on evaluating `#[cfg()]` attributes [2166](https://github.com/intellij-rust/intellij-rust/pull/2166)
* Make (currently disabled) "unresolved reference" inspection work on all kind of unresolved reference
(other than modules and enums) to find stuff that needs work

[@farodin91]:
* Fix ([1930](https://github.com/intellij-rust/intellij-rust/issues/1930))

[@mkaput]:
* Lurking around and yelling on typos and bad formatting in PRs

[@Undin]:
* Look at all PRs
* Thinking about [1593](https://github.com/intellij-rust/intellij-rust/issues/1593)
* Support Sized, Send & Sync traits auto-derive ([1751](https://github.com/intellij-rust/intellij-rust/issues/1751))
* Sized error annotations and quick fixes
* Auto import intension ([1737](https://github.com/intellij-rust/intellij-rust/issues/1737))
  * ~Initial implementation~
  * Support reexports
  * Inspection instead of intention
* Implement `build` action for small IDEs

[@oleg-semenov]:
* Finished: Type inference of `impl Trait` [1692](https://github.com/intellij-rust/intellij-rust/issues/1692)
* Trying: Quick fixes on type mismatch [1730](https://github.com/intellij-rust/intellij-rust/issues/1730)

[@matklad]: https://github.com/matklad
[@vlad20012]: https://github.com/vlad20012
[@kumbayo]: https://github.com/kumbayo
[@farodin91]: https://github.com/farodin91
[@mkaput]: https://github.com/mkaput
[@Undin]: https://github.com/Undin
[@oleg-semenov]: https://github.com/oleg-semenov