This page contains a short-term worklist for IntelliJ-Rust contributors

[@vlad20012]:
* Macros! Macros!! Macros!!!
* Investigate performance & memory usage
* Continue to make the truly ultimate type inference
  * Better support trait objects
  * match -> ! (see https://github.com/intellij-rust/intellij-rust/compare/poe branch for a test)

[@kumbayo]:
* Work on navigation related to trait impls [2163](https://github.com/intellij-rust/intellij-rust/pull/2163)
* Work on evaluating `#[cfg()]` attributes [2166](https://github.com/intellij-rust/intellij-rust/pull/2166)
* Make (currently disabled) "unresolved reference" inspection work on all kind of unresolved reference
(other than modules and enums) to find stuff that needs work

[@farodin91]:
* Fix issues in my open PR

[@mkaput]:
* Lurking around and yelling on typos and bad formatting in PRs

[@Undin]:
* Look at all PRs
* Thinking about [1593](https://github.com/intellij-rust/intellij-rust/issues/1593)
* Support Sized, Send & Sync traits auto-derive ([1751](https://github.com/intellij-rust/intellij-rust/issues/1751))
* Improve auto import
* Improve quick doc: [667](https://github.com/intellij-rust/intellij-rust/issues/667) [1875](https://github.com/intellij-rust/intellij-rust/issues/1875) [2327](https://github.com/intellij-rust/intellij-rust/issues/2327)

[@oleg-semenov]:
* Trying: Quick fixes on type mismatch [1730](https://github.com/intellij-rust/intellij-rust/issues/1730)

[@Jezza]:
* Ongoing: Expanding the spacing support within the formatter.
* Poking: Interested how the macro expansion works, and looking into possible improvements...
* Poking: Gonna poke around and see if there's a formal borrowck impl. (I remember seeing something with Datalog. If that's the case, it should make our borrow checker a lot more consistent with rustc.)

[@matklad]: https://github.com/matklad
[@vlad20012]: https://github.com/vlad20012
[@kumbayo]: https://github.com/kumbayo
[@farodin91]: https://github.com/farodin91
[@mkaput]: https://github.com/mkaput
[@Undin]: https://github.com/Undin
[@oleg-semenov]: https://github.com/oleg-semenov
[@Jezza]: https://github.com/Jezza