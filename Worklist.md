This page contains a short-term worklist for IntelliJ-Rust contributors


[@matklad]: 
* fix comment at the first column
* refactor statement up/down mover
* Find more spikes for macros.
* IDEs blog post

[@vlad20012]:
* Investigate performance & memory usage
* Make the truly ultimate type inference
  * Method ambiguity resolution (whene multiple methods with the same name but in different impls with different trait bounds)
  * Enable `impl<T: Bound> Trait for T {}`
  * Enable associated type bindings (`Iterator<Item=T>`)
  * Better support trait objects
  * Fix [#1753](https://github.com/intellij-rust/intellij-rust/issues/1753) (it's blocked on previous option)
  * match -> ! (see https://github.com/intellij-rust/intellij-rust/compare/poe branch for a test)

[@kumbayo]:
* Do not require `#[macro_export]` for macros inside the same crate
* Properly handle multiple `#[derive(Xxx)]` attributes
* Show no error on `unsafe impl<#[may_dangle] T> Drop for Vec<T>` because of #[may_dangle] attribute
* Immediately update the Structure view on text/code structure changes
* Make (currently disabled) "unresolved reference" inspection work on all kind of unresolved reference
(other than modules and enums) to find stuff that needs work

[@farodin91]:
* Start working on test support for example java (wait for merging #https://github.com/rust-lang/rust/pull/44813)

[@mkaput]:
* Lurking around and yelling on typos and bad formatting in PRs

[@Undin]:
* Thinking about [1593](https://github.com/intellij-rust/intellij-rust/issues/1593)
* Const expr evaluation to calculate array size
* Support Sized, Send & Sync traits auto-derive ([1751](https://github.com/intellij-rust/intellij-rust/issues/1751))
* Sized error annotations and quick fixes
* Rust project creation in small IDEs ([557](https://github.com/intellij-rust/intellij-rust/issues/557))

[@oleg-semenov]:
* Trying [1692](https://github.com/intellij-rust/intellij-rust/issues/1692)

[@matklad]: https://github.com/matklad
[@vlad20012]: https://github.com/vlad20012
[@kumbayo]: https://github.com/kumbayo
[@farodin91]: https://github.com/farodin91
[@mkaput]: https://github.com/mkaput
[@Undin]: https://github.com/Undin
[@oleg-semenov]: https://github.com/oleg-semenov