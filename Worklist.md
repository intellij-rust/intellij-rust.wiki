This page contains a short-term worklist for IntelliJ-Rust contributors


[@matklad]: 
* match -> !
* create executable in import project?
* Audit thread safety of `RustProjectSettingsService`
* Rename RsCompositeElement -> RsElement
* Rename parentOfType? (bikeshed the name?)
* Follow up on https://github.com/intellij-rust/intellij-rust/pull/1849 and https://github.com/intellij-rust/intellij-rust/pull/1868
* Follow up on https://github.com/intellij-rust/intellij-rust/pull/1862
* https://github.com/intellij-rust/intellij-rust/issues/1876
* https://github.com/intellij-rust/intellij-rust/issues/1753#issuecomment-331913242
* Attach comments to match arms
* Investigate memory usage
* Investigate performance
* Setup performance tests?
* check if we can use TestDialogManager for some of our tests?
* Reenable private property naming inspection

[@vlad20012]:
* Write about E-Mentor to Contributing.md
* Make the truly ultimate type inference
  * Rewrite ImplLookup
  * Fix [#1753](https://github.com/intellij-rust/intellij-rust/issues/1753) (it's blocked on previous option)
  * Fix deref-coerced method receiver substitution
* (a little bit later) Start implementing macros

[@kumbayo]:
* Continue work on [#1802](https://github.com/intellij-rust/intellij-rust/pull/1802)
* Show no error on `unsafe impl<#[may_dangle] T> Drop for Vec<T>` because of #[may_dangle] attribute
* Immediately update the Structure view on text/code structure changes
* Make (currently disabled) "unresolved reference" inspection work on all kind of unresolved reference
(other than modules and enums) to find stuff that needs work

[@farodin91]:
* Start working on test support for example java (wait for merging #https://github.com/rust-lang/rust/pull/44813)
* Extend current state of method extraction (currently working on return parameter)
* Annotate cargo toml with line marker docs

[@mkaput]:
* Lurking around and yelling on typos and bad formatting in PRs

[@Undin]:
* Thinking about [1593](https://github.com/intellij-rust/intellij-rust/issues/1593)
* Const expr evaluation to calculate array size

[@matklad]: https://github.com/matklad
[@vlad20012]: https://github.com/vlad20012
[@kumbayo]: https://github.com/kumbayo
[@farodin91]: https://github.com/farodin91
[@mkaput]: https://github.com/mkaput
[@Undin]: https://github.com/Undin