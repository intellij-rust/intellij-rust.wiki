This page contains a short-term worklist for IntelliJ-Rust contributors


[@matklad]: 
* https://mail.google.com/mail/u/1/#inbox/15f6d21919c2e3c3
* https://github.com/intellij-rust/intellij-rust/issues/1923#issuecomment-340611415
* https://mail.google.com/mail/u/1/#inbox/15f6d56d107a5a05
* Version info label on new project dialog is not updated properly
* Revive rust nightly testing
* Ask gromopetr:
  - Is there IntelliJ implementation of `java.nio.Path` which handled tmpfs
  - How do I solve (Path/findFileByIoFile) problem?
* Select current project
* Rename RsCompositeElement -> RsElement
* Rename parentOfType? (bikeshed the name?)
* https://github.com/intellij-rust/intellij-rust/issues/1876
* https://github.com/intellij-rust/intellij-rust/issues/1753#issuecomment-331913242 (https://github.com/intellij-rust/intellij-rust/compare/none-is-const)
* Attach comments to match arms
* Investigate memory usage
* Investigate performance
* Setup performance tests?
* check if we can use TestDialogManager for some of our tests?
* Reenable private property naming inspection

[@vlad20012]:
* match -> ! (see https://github.com/intellij-rust/intellij-rust/compare/poe branch for a test)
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
* [1955](https://github.com/intellij-rust/intellij-rust/issues/1955)

[@matklad]: https://github.com/matklad
[@vlad20012]: https://github.com/vlad20012
[@kumbayo]: https://github.com/kumbayo
[@farodin91]: https://github.com/farodin91
[@mkaput]: https://github.com/mkaput
[@Undin]: https://github.com/Undin