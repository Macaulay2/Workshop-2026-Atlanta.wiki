# Wednesday

## Interface discussion (09:30–10:15)

VSCode:
1. The group tested the existing code.
2. Want more control over input to...
3. See the Zulip site for more info/desires.

Jupyter:
1. Check if the slide mode works.
2. Better interrupting calculations.
3. Graphics
4. Progress bars (tqdm)

M2web: 
1. Make it as easy as possible for a sysadmin to install a local version of Macaulay2Web for logged in users (easier to convince them to allow from a security perspective). https://github.com/pzinn/Macaulay2Web
2. Make it easier/more obvious how to upload updates to packages.
3. Allow other VSCode features.  Standardise (e.g. add line numbers to editor).  The philosophy is that M2web will be the introduction to M2 for many people, particularly the less computer savvy, and it should be as easy as possible to move to VSCode from M2web.
4. Make Macaulay2Web easier to find on the M2 website.
5. Give information on memory usage.

## AI discussion (10:45–12:00)
Intro:
- [AI and M2: the future](https://macaulay2.github.io/Workshop-2026-Atlanta/AI-future-M2/slides.html) -- disclaimer: AI created these slides.
- [Human and/or/vs. Machine](https://macaulay2.github.io/Workshop-2026-Atlanta/AI-future-M2/human-and-or-vs-machine.html) -- the first slide here explains what prompts were given to AI (for the above deck of slides); the last slides oulines possible directions of discussion.

M2 coding assistant:
- Should we?
- Create a document with benchmarked tasks in _Macaulay2_ language; allow packages to add material
- Create independence of paid A.I. models
- Use *all* data available via M2web?
- A.I. like markdown more than html?

A.I. usage policies:
- list of topics around governance
- standards for pull requests, package contributions, attribution, A.I. disclosure
- collect best practices
- ethics
- handling increased volume

Educational effort
- What can be safely/effectively delegated to A.I.? 
- Want understanding rather than answers?
- Student presentations rather than just answers.
- Develop an appreciation for code and algorithms.
- Need more high-quality introductory material.

Analysis of code base
- Illustrated use of A.I. in build process
- Created dependence graphs for packages
- Profiling code
- Creating/simplifying documentation?
- Find mathematical issues?

## Brainstorming session (13:30–14:30)

1. Tutorials and style writing guides: how to present, expected output of packages, textbooks,...
2. Preview of next week
3. Engine/Core *Macaulay2* topics: data structures, cloud, parallel, etc.
4. Communicating algorithms: design choices, references, explaining engine/core *Macaulay2*, depth of explanation?
5. Package ecosystem: expectations, responsibilities & maintenance, reviewing pull request guidelines
6. D-language and interpreter: remove and replace D-language, speed, maintenance costs
7. A.I.: see this morning, assessing packages
8. Verifiable/Certified code: provenance system, knowledge graphs
9. Community development: types of workshops, locations, recruitment, maintaining websites, reviewing pull requests, news letter

## Packages (15:00–17:00)

- Introductory guides for writing package (webpage + wiki)
- Hierarchy of packages: add small timeline of changes; version/date; dependences; convert stars to pages and add link; size, curated lists?; need better description for many packages 
- Policies: what are the technical demands/requirements on package; best practices and policies; licenses; each package will have **a** maintainer; each package will have an A.I. use disclosure; packages need to have an explicit open source license;
- Handling imperfect packages: how to merge and consolidate packages; create explicit list; if there is a maintainer, then send bug reports, new functionality requested, and issues reports directly to maintainer; if there is no maintainer, then the package gets labelled as orphaned and needs a foster parent; eliminate multiple sources of truth
- Management: shift responsibilities from a small group of core developers to the large community of users; build documentation independently (see documentation without all *Macaulay2*); special packages endorsed by developers versus community package not included with distribution, need much better ```needsPackage``` that allows for links

***

# Thursday

## A.I. policies and best practices (09:00–10:30)

## Colloquium by Michael Stillman (11:00–12:00)

## *Macaulay2* engine and core (13:30–14:30)
- parallel apply: is always slower that apply (this is a bug!)
- parallel race: the killing processes need improvement
- mutex: memory management for parallel processes needs improvement
- Working on a cluster: setup varies wildly; expect to build from source; "containerizing"; package managers, adding checkpoints
- ```genericMatrix``` should be row major rather than column major
- better operations at top level: $O(1)$ list operations (see active pull request); have "HashTable" maintain order; linked list data type; lazy evaluation as the standard; documentation should clarify when to use which data type; documentation should clarify its target audience (there are multiple different audience).
- debugger adaptor protocol (DAP): click to add break points; step through code; stack trace

## Community (15:00–17:00)
- Increasing the number of people who use *Macaulay2*, come to workshops, write packages, participate in internals meetings, write engine code
- Is the *Google* group working?
- Is *Zulip* working?
- Increase number of workshops organized outside of the United States of America
- More online workshops?
- Involvement in *Google* Summer Code and Github Education
- Greater recognition of various levels of contributors to *Macaulay2*
- Support of using *Macaulay2* in classes/teaching
- Hosting regular office hours?

***

# Friday

## Collaborating with other software projects (09:00–10:15)

- *Julia*: how to call *Macaulay2* of a Gröbner basis; similar to *SAGE* (string to M2); JSON of math (MRDI); need to send request (JSON-RPC).
- *GAP*: wishlist (permutation groups, matrix, finitely presented, enumerating orbits for group actions); types in *Macaulay2*; best way to interface; character theory; Galois action on number fields; PARI/GP; Lie groups/algebra; cyclotomic fields
- *SAGE* math cells / *Macaulay2* lite: Mathematica user with large polynomial system that does not to learn *Macaulay2*; website with easy instructions; lightweight *Macaulay2* binary
- *Package*: guidelines in line with existing philosophy; through an interface wrapper; justify run commands in pull request; guidance for citations; verbosity?

## Tutorials, writing, and other communications (10:45–12:00)

- How should tutorials be included in basic documentation?
- Other locations for tutorials: M2web is a possibility; move to wiki?
- Multiple sources of truth is a significant issue
- Review how new users see *Macaulay2*: need multiple pathways (see Lean game); learn M2; need more local updates information; videos; *Tic Tok*
- phone/iPad/friendly style
- repository for teaching related materials
- showcase of examples
- regular *Macaulay2* seminar: online, how often?
- what are the target audiences for *Macaulay2*?
- technical book(s) on *Macaulay2*
- book for newer users
- collection of more advanced style guides?
- editor for a/the wiki

## Preview of *Building the Future of Macaulay2* (13:30–14:30)
- standup meeting: focus on team goals for the second part of the conference 

## Long term goals and plans (15:00–16:00)
- have a prioritize list of things to change in C/C++ engine; make the code base understandable to a larger number of people
- mechanism for delegating software tasks
- identifying key weaknesses: eliminating the d-language
- leadership team with clear duties and processes for continuity (point system?)
- better resources in terms of tutorials, documentation, books, ...
- verify algorithms in *Macaulay2*
- mentorship structure
- group actions, working over $\overline{\mathbb{Q}}$ and $\overline{\mathbb{F}_{p}}$, Lie algebras, noncommutative rings (associative algebras, Gröbner algebras), finitely presented algebra/groups, real algebraic geometry, sparse computations
- centralize and optimize the Gröbner engine
- low memory algorithms
- parallelization
- get more people paid for working on *Macaulay2*
- donation mechanism
- regular news letter
- expository articles in various "natural" places

## Governance (16:00–17:00)
- overview of existing leadership positions, responsibilities, etc.
- concrete suggestions for new positions

***