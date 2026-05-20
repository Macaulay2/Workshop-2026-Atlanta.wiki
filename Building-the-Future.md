TBD

### Group on C++ Refactoring

Working off of [this repo](https://github.com/MichaelABurr/M2). Current tasks and learning topics:

  1. Add documentation for building from source
  2. Create new documentation of engine routines and classes with doxygen
  3. Create and revise unit tests for engine routines
  4. Improve naming conventions for engine and interpreter functions
  5. Re-organize engine files and modernize (reduce usage of "buffer.hpp" and "error.h")

Documentation for all sub-directories of Macaulay2 repository (`stable` branch) was generated in an overnight autonomous Claude session and is currently being hosted [online on this webpage](https://atawfeek.com/M2/web/). This corresponds to the markdown files appearing in the draft pull request [#4307](https://github.com/Macaulay2/M2/pull/4307). The next usage of this generated documentation is to iterate over the files in the engine `/e/` and include a subset/summary/condensed portion of the Markdown for that file into its Doxygen comments at the top. This should be carefully audited.

Other helpful links made:
* [Macaulay2 Internals](http://atawfeek.com/M2-engine/web/)
* [Macaulay2 Engine Visual](https://atawfeek.com/M2-engine/engine/)
* [Macaulay2 Engine Doxygen](https://atawfeek.com/M2-engine/docs/)


### Group on Interfaces

#### VS Code
- Current vsix file can be found [here](https://github.com/Macaulay2/vscode-macaulay2/blob/master/releases/macaulay2-0.7.0.vsix). Download this, and then you can install it into your vscode by navigating to to extensions tab, clicking the three dots in the top right corner, and "installing from VSIX".
- We are currently not attempting to write new features. All effort is instead going towards making sure the code is safe and stable.

#### Emacs
- changed so that `M2` is started automatically when sending lines [#92](https://github.com/Macaulay2/M2-emacs/pull/92)
- ~~fixed highlighting bug in resolutions [#94](https://github.com/Macaulay2/M2-emacs/pull/94)~~ (outdated, see #96)
- first working version of automatic latex rendering [#93](https://github.com/Macaulay2/M2-emacs/pull/93), requires cleanup
- deregistered `--` as comment delimiter in output blocks [#96](https://github.com/Macaulay2/M2-emacs/pull/96)
- enable `m2-mode` for `.d` and `.dd` files [#97](https://github.com/Macaulay2/M2-emacs/pull/97)

#### Python interface to M2

- [passagemath-macaulay2](https://pypi.python.org/pypi/passagemath-macaulay2) ships the [M2 interface from the Sage library](https://github.com/passagemath/passagemath/blob/main/src/sage/interfaces/macaulay2.py)
  - In Google Colab, just use `%pip install passagemath-macaulay2`
- passagemath-macaulay2 updated to Macaulay2 1.26.05 in [passagemath/passagemath#2378](https://github.com/passagemath/passagemath/pull/2378), shipped in [passagemath-10.8.5.rc2](https://github.com/passagemath/passagemath/releases/tag/passagemath-10.8.5.rc2)
  - In Google Colab, just use `%pip install --pre passagemath-macaulay2`
- Draft PR to build M2 shared libraries with the cmake build system: [Macaulay2/M2#4319](https://github.com/Macaulay2/M2/pull/4319)
- Help/advice wanted: Translate Macaulay2 tutorials to Python [passagemath/passagemath#1002](https://github.com/passagemath/passagemath/issues/1002)

#### M2 plugin for NeoVim

- The updated repository is [here](https://github.com/feynhat/macaulay2.nvim).
- We have fixed some bugs in the REPL mechanism.

### Group on Public Relations

- Construct a candidate Macaulay2 website that: is modern, inviting to newcomers, emphasizes community, and is easy to update/maintain
- Organize a Macaulay2 logo design contest
- Develop social media activities
- Brainstorming about newsletter, expository articles, etc.

### Group on Packages

- Package Contribution Pull Request Template (feedback requested)
- Contributing and Maintaining Packages Policy (feedback requested)
- Updates to the following documents:
    - Package template
    - "How to write your first package"
    - Package "Best Practices" (1-2 pages)
    - Package Style Guide
- Dependency Analysis
    - Help identify packages needing maintainers
    - Determine tags for packages for forming hierarchies


### Group on Documentation
**Leaders:** Ayah Almousa and David Eisenbud

**Other Members:** Michael Brown, Joel Dodge, Griffin Edwards, Kisun Lee

Many tasks for updating the documentation can be found on this project board: https://github.com/users/aalmousa/projects/2

We worked on Ayah's fork of M2 on the doc-updates branch: https://github.com/aalmousa/M2/commits/doc-updates/


#### What we did this week:
* Began an overhaul of the front page of the documentation and added missing examples to many doc nodes across packages
* Moved tutorials to a new "Tutorials" package
* Added missing documentation for many of the algebra packages
* Added a new tutorial for Numerical Algebraic Geometers; updated missing documentation across the NAG packages; and began writing a guide for debugging/error handling for users with little CS background
* Began a new mathematical tutorial showcasing several homological algebra packages
* Began consolidating RandomObjects / RandomCurves packages into one

#### Future goals/questions to tackle:
* Continue chipping away at issues on the M2 refresh project
* Continue front page overhaul
  - "First session" should be short, assume little background, and be user friendly
  - "Using the Macaulay2 language" should have tutorials/guides focused on manipulating basic data types with little math OR computer science background
  - "Doing Mathematics" Tutorials should indicate clearly what the mathematical prerequisites are and what field they are targeting
  - "Developer's Corner" should have more thorough and up to date guides for using the debugger, handling errors, and contributing to M2 for mathematicians with little CS knowledge
* Allow ability to use Markdown for writing documentation (would this replace SimpleDoc? Or would there be a helper to convert from Markdown to SimpleDoc?)
* Many packages need their Keywords updated.
* Updating the documentation in the Core is a huge pain. How to make this process easier for the average user?
* Make a DocumentationAudit package mimicking the TestAudit package produced by the test group for diagnosing missing documentation.