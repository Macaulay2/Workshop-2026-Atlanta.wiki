TBD

### Group on C++ Refactoring

Working off of [this repo](https://github.com/MichaelABurr/M2). Current tasks and learning topics:

  1. Add documentation for building from source
  2. Create new documentation of engine routines and classes with doxygen
  3. Create and revise unit tests for engine routines
  4. Improve naming conventions for engine and interpreter functions
  5. Re-organize engine files and modernize (reduce usage of "buffer.hpp" and "error.h")

Overview of Macaulay2 engine AI-generated documentation status:

The majority of this content exists on the [M2-engine](https://github.com/andrew-tawfeek/M2-engine/) repository. To be more detailed, in this repository there exist three notable branches:

1. **[stable](https://github.com/andrew-tawfeek/M2-engine/tree/stable)** branch
*This corresponds to [PR #4307](https://github.com/Macaulay2/M2/pull/4307) into Macaulay2:development.*

This generated a Markdown file for every directory (named `README.md`) and every file, within its containing directory (named `file-FILENAME.md`). There are 618 markdown files in total. The top-level `README.md` serves as a table of contents for the rest of the markdowns.

2. **[web](https://github.com/andrew-tawfeek/M2-engine/tree/web)** branch
*This does not have an associated PR.*

This is a check-out from the stable branch (and notably therefore *has all the markdown files*). On this branch, there are two top-level folders that now exist:
- `/web/`: this contains the HTML/JS for serving the markdown-navigation webpage
- `/docs/`: this contains the generated-Doxygen HTML from the **doxygen** branch (#3 below) -- notably the C++ comments that generate this documentation *do not exist on the *web* branch*.
Both items above (the `/web/` and `/docs/` webpages) are being live-hosted for everyone to view currently through my GitHub pages, so they can be accessed anytime here:
http://atawfeek.com/M2-engine/web/
https://atawfeek.com/M2-engine/docs/


3. **[doxygen](https://github.com/andrew-tawfeek/M2-engine/tree/doxygen)** branch
*This corresponds to [PR #4337](https://github.com/Macaulay2/M2/pull/4337) into Macaulay2:development.*

This branch *does not have any Markdown files*.  It also does not have the `/web/` and `/docs/` directories. This branch only has comments throughout the C++ code that describe the file -- with the sole purpose of having an "AI-generated description" at the bottom of every file in a Doxygen compilation. Scroll to the bottom of [this page](https://atawfeek.com/M2-engine/docs/aring-_c_c_8hpp.html) for `aring-CC.hpp` for an example.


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
- We have added syntax highlighting in the REPL window.

### Group on Public Relations

- Construct a candidate Macaulay2 website that: is modern, inviting to newcomers, emphasizes community, and is easy to update/maintain
- Organize a Macaulay2 logo design contest
- Develop social media activities
- Brainstorming about newsletter, expository articles, etc.

# Packages Group Summary
**Sean Grate**, **Diane Maclagan**, *Kalina Mincheva*, *Frank-Olaf Schreyer*

## Writing the Package
- Refreshed "Writing your first package"
- New fields in the package template
    - `Maintainer` moved out of `Authors`
    - `Orcid` added to `Authors`
    - Added `Abstract`, `MSC`, `Areas` (think: "Numerical Algebraic Geometry"), `Keywords` (think: arXiv keywords)
    - Changed the order of the fields displayed in the documentation
- Best practices for writing packages
    - Organization of methods, documentation, tests
    - Interfacing
    - Code quality and style
    - Guidance on constructing tests (see Testing group)

## Contributing and Maintenance
- New Package Pull Request Template (based on [Jay's](https://github.com/Macaulay2/M2/pull/4306))
    - "Pre-Flight Checklist"
    - AI Use Disclosure
    - License
- Policy for contributing and maintaining packages
    - Details how to contribute to existing packages
    - Procedures for orphaning packages
- Identified candidate maintainers as well as candidate orphaned packages
    - Special cases? `Matroids`, `Polyhedra`, ???

## Coming Soon
- Pull requests
    - New Package Pull Request Template
    - `newPackage` options (fields like `Maintainer`)
- Macaulay2 Package Browser
- AI Use Policy draft (see Diane Maclagan)


## Topics to Consider in the Future
- Timeline for updating existing packages to comply with new standards and practices
- Consolidating and splitting packages
    - Candidates? (see Sean Grate)
- Deprecating packages
    - Warnings to the user?
    - Standard timeline (e.g., one year)?
- How to incorporate community or external packages
    - `getPackage "someURL"`
    - Should they be viewable with some option in the Macaulay2 Package Browser?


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