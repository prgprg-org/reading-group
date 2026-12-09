# PRG • PRG Reading Group

- **When and where?** We meet on Wednesday 10:00, (roughly) every two weeks, alternating between MFF and FIT
- **Email updates** Sign up [here to receive email updates about meetings](https://forms.gle/ZBNJS5QdCa7CvAxV7).
- **What paper?** Post ideas and vote [using Github issues](https://github.com/prgprg-org/reading-group/issues)!

## :alarm_clock: Next Meeting

### Wednesday, 16 December 2026, 10:00 (FIT)

- **What:** CloudBuild: Microsoft's Distributed and Caching Build Service by Hamed Esfahani, Jonas Fietz, Qi Ke, Alexei Kolomiets, Erica Lan, Erik Mavrinac, Wolfram Schulte, Newton Sanches, and Srikanth Kandula
- **Paper:** [https://doi.org/10.1145/2889160.2889222](https://doi.org/10.1145/2889160.2889222) (or on Microsoft's website [PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/06/q_signed-2.pdf))
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Volodymyr Plita
- **Comment:** When is it safe for a build system to skip work? Ideally only when you can prove the task would produce the same output, but real build languages under-specify dependencies and real tools are non-deterministic. Instead of forcing teams to rewrite their build specs, CloudBuild accepts any build language that fulfills a file IO based contract, infers hidden dependencies automatically, and handles non-determinism so a stale cached artifact is never used. Skip the Section 2 primer if you know Make and Bazel, and read the design in Section 3, especially 3.3 on dependency extraction and 3.5 on the cache. Section 4 is the fun part: measured speedups of 1.3× to 10× and the onboarding war stories.

## :books: Past Meetings

### Wednesday, 2 December 2026, 10:00 (FIT)

- **What:** Fast Constraint Synthesis for C++ Function Templates by Shuo Ding and Qirun Zhang  
- **Paper:** [https://doi.org/10.1145/3720422](https://doi.org/10.1145/3720422)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Vojtěch Brezina
- **Comment:** Every C++ programmer knows the pain of a template error spewing pages of instantiation trivia instead of telling you what your type is actually missing. C++20 concepts were supposed to fix this, but writing constraints by hand is its own chore, and nobody is going to retrofit them onto a legacy codebase. This paper asks the obvious follow-up: why can't the compiler just infer the constraints from the template body? Section 2 gives the answer, the precise set of types a template accepts is uncomputable, so the tool settles for a sound under-approximation (constraints that may admit too much but never reject a type that would have compiled). The core of the paper is a lightweight inter-procedural static analysis built on the Clang frontend. Read "Preliminary" for the undecidability argument and the problem setup, and "Approach" for the mechanics (skim the simplified calculus and typing rules if the formalism gets heavy, the real action is in the backmap and the disjunctive overload handling); the case studies in Section 5 show concrete before/after error messages and are the most fun part, and Section 6.1 explains how inferred constraints get matched with named concepts so the output reads like `std::input_iterator` instead of a wall of conjunctions. Skim the evaluation section for the numbers. 

### Wednesday, 18 November 2026, 10:00 (FIT)

- **What:** Object-oriented programming with flavors by David A. Moon  
- **Paper:** [https://doi.org/10.1145/28697.28698](https://doi.org/10.1145/28697.28698)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Matej Pramnik
- **Comment:** This paper describes Symbolics' 1986 redesign of Flavors, the object-oriented extension of Lisp born at the MIT Lisp Machine group in 1979 that introduced *mixins* to the world. The redesign is notable for replacing message passing with *generic functions* (separating the operation from the receiver's class, decades before this was mainstream), ordered multiple inheritance of flavor components, and a rich, user-extensible *method combination* facility (:before/:after daemons, wrappers, whoppers, `define-method-combination`), all compiled into efficient "combined methods" for high run-time performance. Flavors directly shaped CLOS, which the author co-designed, and through it every modern metaobject protocol. Read "History of Flavors" and "Basic Flavors Concepts" for the core model, and "Method Combination" plus "Defining New Method-Combination Types" for the paper's most influential idea; skim "Program Development Tools" and "Efficiency Considerations" (tools and timings for long-gone Symbolics hardware). At only 8 pages it reads quickly, and it shows how many ideas we consider _modern_ OOP were already fully formed on Lisp machines.

### Wednesday, 4 November 2026, 10:00 (FIT)

- **What:** Metaobject Protocols for Julia by Marcelo Santos and António Menezes Leitão
- **Paper:** [https://doi.org/10.4230/OASIcs.SLATE.2022.13](https://doi.org/10.4230/OASIcs.SLATE.2022.13)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Michal Zacek
- **Comment:** This paper proposes a metaobject protocol (MOP) for Julia, adding a CLOS-style object system implemented entirely with Julia's own metaprogramming (macros) and its JIT's run-time type specialization, claiming *zero runtime overhead*. Julia is interesting here as the host language: it deliberately lacks a rich object system (no inheritance from concrete types, composition over inheritance), yet its multiple dynamic dispatch and specialization-based compilation let the authors layer classic MOP features on top without paying for them at run time. Read Section 1 for the motivation and Julia background, and Section 3 for the core solution. Skim Section 2 if you're not familiar with the CLOS MOP (the classic "Art of the Metaobject Protocol" lineage). The article shows how much of a language can be rebuilt *from within*, treating language semantics as a user-extensible program.

### Wednesday, 21 October 2026, 10:00 (FIT)

- **What:** Interactive Data Analysis with Lively Typed Tables by Alexander Bandukwala and Cyrus Omar  
- **Paper:** [https://doi.org/10.1145/3839501](https://doi.org/10.1145/3839501)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Oliver Tušla
- **Comment:** This paper introduces HazelLab, an extension of the live gradually typed functional programming environment Hazel. It reimagines working with tabular data compared to typical data science workflows: tables are sequences of labeled tuples, with best-effort typing of schema-changing operations (pivots, unstacks, one-hot encodings), live typing (feeding runtime-observed types back into the static checker), and rich probes (editable table views of live values). Read Sections 1–2 for the motivation and tutorial, and Sections 3.3–3.4 for live typing and rich probes, the paper's core ideas; Sections 3.1–3.2 (type-system details) and Section 4 (B2T2 benchmark and 7-participant user study) can be skimmed. Section 5 (related work) and the appendices (references, formal details) can be skipped. Interactive programming systems aid in understanding our programs and data, and this paper explores how to reimagine working with tabular data compared to typical workflows found in data science.

### Wednesday, 23 September 2026, 10:00 (FIT)

Two articles this time!

- **What:** Introduction to the reading group, then _On understanding data abstraction, revisited, by William R Cook_, then _Computer Science Achievement and Writing Skills
Predict Vibe Coding Proficiency by Sverrir Thorgeirsson, Theo B. Weidmann and Zhendong Su_
- **Papers:** [https://dl.acm.org/doi/abs/10.1145/1640089.1640133](https://dl.acm.org/doi/abs/10.1145/1640089.1640133) and [https://arxiv.org/pdf/2603.14133](https://arxiv.org/pdf/2603.14133)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Pierre Donat-Bouillud, Filip Křikava, Tomas Petricek
- **Comment:** The first article looks at the differences between abstract data types and objects. The second one wonders whether computer skills or even writing skills are still useful for LLM-driven programming. The authors find that both writing skill and CS achievement are significant predictors of vibe-coding performance, and that CS achievement remains a significant predictor after controlling for domain-general cognitive skills. This is an article from the human-computer interaction community and it shows how to setup an experiment that studies interaction between coding agents and students.


### Wednesday, 24 June 2026, 10:00 (FIT) 

- **What:** Understanding and Finding JIT Compiler Performance Bugs by Zijian Yi, Cheng Ding, August Shi and Milos Gligoric
- **Paper:** [https://dl.acm.org/doi/abs/10.1145/3798245](https://dl.acm.org/doi/abs/10.1145/3798245)
- **Where:** Room TH-A:942, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Pierre Donat-Bouillud
- **Comment:** JIT compilers might have software bugs, and fuzzing, especially differential fuzzing, has often been used to find those bugs (mostly in JS engines).  This article shows how differential testing can be used to find performance bugs in a JIT compiler, and not only compilation performance bugs but also runtime performance bugs. This is demonstrated on 2 Java JIT compilers, Oracle Hotspot and Graal. Sections 3 to 5 describe an empirical study of performance bugs in the 2 java compilers and on 2 JS JIT compilers. Section 6 has the actual differential performance testing algorithm.


### Wednesday, 10 June 2026, 10:00 (MFF) 

- **What:** Chains of Meaning in the STEPS System by Ian Piumarta, VPRI Internal Memo 2009  
[PDF](https://tinlizzie.org/VPRIPapers/m2009011_chns_mng.pdf)  
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))  
- **Who:** Joel Jakubovic  
- **Comment:** "[STEPS Towards New Computing](https://tinlizzie.org/VPRIPapers/tr2012001_steps.pdf)" was a US NSF-funded project 2007-2012 to reduce the bulk of the personal computing tech stack to under 20,000 lines of code (in as many domain-specific languages as would achieve this). This memo illustrates the idea of a STEPS "Chain of Meaning" (CoM) using a complete example that converts a textual representation of abstract syntax trees into executable native code for the Intel 386. Simplicity and clarity at each stage in the chain are the primary goals of this example CoM.  
- **Why are you interested in it or why should it be a good idea?**
It's a concrete example of the OMeta meta-DSL for rapidly prototyping ad-hoc domain-specific languages. The design of OMeta in the Appendix is an interesting case of compressing all the main DSL tasks into a single notation (freely mixing the parsing of concrete syntax, the parsing of abstract *structures*, and the compilation/execution thereof). I wonder what relation it has to parser combinators. I also wonder how to generalise the idea to more general notations that aren't necessarily textual, and why OMeta's successor Ohm decided to split the "semantic actions" from the "parsing".

Note that because I found the memo's presentation choices a bit annoying, I wrote notes in a [blog post](https://programmingmadecomplicated.wordpress.com/2025/11/24/notes-on-chains-of-meaning-in-steps/) that I wish I could have read first.

### Wednesday, 27 May 2026, 10:00 (FIT) 

- **What:** The implicit calculus: a new foundation for generic programming by Bruno C.d.S. Oliveira, Tom Schrijvers, Wontae Choi, Wonchan Lee, Kwangkeun Yi
- **Paper:** [https://dl.acm.org/doi/10.1145/2254064.2254070](https://dl.acm.org/doi/10.1145/2254064.2254070)
- **Where:** Room TH-A-1435, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Tianyao Zhou 
- **Comment:** This paper formally captures the Scala's implicit in a core calculus. Novelty of this calculus is partial resolution and higher-order implicit rules. The implicit calculus provides a formal model of implicits, which can be used by language designers to study and inform implementations of similar mechanisms in their own languages. Reading section 1 and 2 is enough to understand the basic ideas. Section 3-5 are more detailed. Section 3 is the formal definition of this calculus. Section 4 is about implementing the calculus in a System F language. Section 5 says the calculus can be used to implement generic programming in a source language. We recommend reading sections 1 and 2 and having a look at section 3.

### Wednesday, 29 April 2026, 10:00 (FIT) 

- **What:** AST vs. Bytecode: Interpreters in the Age of Meta-Compilation by Octave Larose, Sophie Kaleba, Humphrey Burchell and Stefan Marr 2023
- **Paper:** [https://dl.acm.org/doi/pdf/10.1145/3622808](https://dl.acm.org/doi/pdf/10.1145/3622808)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Vojtěch Březina 
- **Comment:** Thanks to partial evaluation and meta-tracing, it became practical to build language implementations that reach state-of-the-art peak performance by implementing only an interpreter.  Folklore tells us that bytecode interpreters are superior to abstract-syntax-tree (AST) interpreters both in terms of memory use and run-time performance. While metacompilers don't seem too widespread yet, it is interesting to look at how using them changes   what a performant implementation looks like. As always with interpreter papers, there are some ways we can try to relate the findings to R. The paper also gives some basic insights into general programming language design. For the rest of the group, they will probably not be that interesting, but since I am still quite new to this field, I hope to start a discussion on some of them. I would recommend everyone else read at least sections 2 and 5, since sections 3 and 4 focus mainly on the used metodology.

### Wednesday, 15 April 2026, 10:00 (MFF) 

- **What:** Interaction Substrates: Combining Power and Simplicity in Interactive Systems, Wendy E. Mackay, Michel Beaudouin-Lafon
- **Paper:** [https://dl.acm.org/doi/full/10.1145/3706598.3714006](https://dl.acm.org/doi/full/10.1145/3706598.3714006)
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Tomas Petricek
- **Comment:** The paper presents an alternative to the typical interfaces of modern software systems - which are either
  simple but limited, or powerful but complex. The idea is to structure systems in terms of substrates that users can
  interact with and manipulate. Let's try to read sections 1-4, which provide an overview of the idea. Sections 5 and 6
  are interesting as they perform rigorous evaluation in terms of human-computer interaction, which may be interesting to
  discuss too if we have time. (The paper specifically does not look at programming environments, but this is the reason
  why I find it interesting for our reading group!)

### Wednesday, 01 April 2026, 10:00 (FIT) 

- **What:** Float Self-Tagging by Olivier Melançon, Manuel Serrano, Marc Feeley
- **Paper:** [https://arxiv.org/abs/2411.16544](https://arxiv.org/abs/2411.16544)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Matěj Kocourek
- **Comment:**  An interesting aspect of self-tagging is that it exploits the fact that floating-point numbers are not uniformly distributed in real programs, so some bit patterns can be repurposed to store type information directly inside the number. This allows both the value and its type to fit into a single machine word without heap allocation, which can significantly improve performance in dynamic languages. Compared to NaN-boxing and pointer tagging, self-tagging combines their advantages while reducing their drawbacks. Experiments show that this approach can eliminate heap allocation for almost all floating-point numbers with negligible impact on overall program performance.

### Wednesday, 18 March 2026, 10:00 (MFF) 

- **What:** Proof Assistants for Teaching: a Survey, by Frédéric Tran Minh, Laure Gonnord & Julien Narboux
- **Paper:** [https://arxiv.org/pdf/2505.13472](https://arxiv.org/pdf/2505.13472)
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Sidney Congard, Jan Liam Verter & Tomas Petricek
- **Comment:** We are interested in making sense of the different kinds of automatic theorem provers and dependently typed languages. This paper is a survey focused on the use of theorem provers in education, which is one interesting angle! It can be also interesting if we wanted to use some theorem provers in teaching ourselves. This is a relatively accessible paper and is not too long (16 pages, with lots of pictures and not many typing rules!), so we encourage attendees to read the entire paper.

### Wednesday, 04 March 2026, 10:00 (FIT) 

- **What:** The Simple Essence of Algebraic Subtyping, Principal Type Inference with Subtyping Made Easy (Functional Pearl), by Lionel Parreaux
- **Paper:** [https://infoscience.epfl.ch/server/api/core/bitstreams/afe084e0-0050-4542-99c7-c499d2fe1620/content](https://infoscience.epfl.ch/server/api/core/bitstreams/afe084e0-0050-4542-99c7-c499d2fe1620/content)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Oliver Tušla
- **Comment:** Traditionally, it was believed that global type inference in the presence of subtyping yields complex, unwieldy types. The MLsub type inference extends traditional Hindley-Milner type inference with subtyping while preserving compact principal types. It alleviates these concerns and produces compact types that are understandable to programmers. However, MLsub is a very complex system that even experienced implementors struggle to grasp. In this paper, Parreaux proposes Simple-sub, a distillation of MLsub to a much simpler algorithm that generates the same results. For the meeting, read section 1 for the introduction on the topic, and section 2.1 for background on MLsub. We will focus on sections 3 and 4, discussing the Simple-sub design and implementation.

### Wednesday, 18 February 2026, 10:00 (FIT) 

- **What:** Python 3 types in the wild: a tale of two type systems, by Ingkarat Rak-amnouykit, Daniel McCrevan, Ana Milanova, Martin Hirzel, and Julian Dolby
- **Paper:** [https://dl.acm.org/doi/10.1145/3426422.3426981](https://dl.acm.org/doi/10.1145/3426422.3426981)
- **Where:** Room T9:346, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Pierre Donat-Bouillud
- **Comment:** This paper explores how developers use these type annotations, the type system semantics provided by type checking and inference tools, and the performance of these tools. It is interesting to see how a static type system can be retrofitted to a dynamic language without type annotations, how one type syntax can lead to 2 different type checking and inference rules (MyPy and PyType), and which type errors they catch. Useful when you want to add a type system to another dynamic language, R! The article is fairly easy to read; you can focus on the fist 2 sections or read the whole article.The article is from 2020 and the Python ecosystem, and
in particular, type annotations, has grown a lot since: [The evolution of type annotations in python: an empirical study](https://dl.acm.org/doi/abs/10.1145/3540250.3549114) has a large scale study of the evolution on more than 1 million commits from nearly 10 000 projects. Another famous article on Python and types is [An Empirical Study of Type-Related Defects in Python Projects](https://ieeexplore.ieee.org/abstract/document/9436020) which compares issues from GitHub and type check results to assess how efficient type checking is a finding bugs, and finds that 15% of the defects could have been prevented by mypy.


### Wednesday, 4 February 2026, 10:00 (MFF) 

- **What:** Code Style Sheets: CSS for Code by Sam Cohen and Ravi Chugh
- **Paper:** [https://arxiv.org/pdf/2502.09386](https://arxiv.org/pdf/2502.09386)
- **Where:** Room S6 (2nd floor), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/cs/prakticke-informace/plan-budovy))
- **Who:** Tomas Petricek
- **Comment:** The paper presents code style sheets - a system for nicely formatting source code that is inspired by CSS. The main technical challenge
    discussed in the paper is how to layout blocks of code that span over multiple lines. The paper is interesting as an example of research that is focused
    more on design than on theory or implementation, although it also comes with a small formalization of the core idea. It is also quite readable! Try
    to read sections 1-4 before coming to the meeting (and maybe have a quick look at illustrations in section 5 and 7).

### Wednesday, 21 January 2026, 10:00 (FIT) 

- **What:** Capturing Types, by Aleksander Boruch-Gruszecki, Martin Odersky, Edward Lee, Ondřej Lhoták, and Jonathan Brachthäuser
- **Paper:** [https://dl.acm.org/doi/pdf/10.1145/3618003](https://dl.acm.org/doi/pdf/10.1145/3618003)
- **Where:** Room TH:A-1435, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Filip Říha
- **Comment:** Capabilities are an alternative for denoting effects like mutability, exceptions or resource management. They are an alternative to the other popular methods, like checked exceptions or monads. The greatest benefit is it that capabilities can be expressed with plain arguments and handle polymorphism "for free".
The paper describes a capture calculus, a type system that allows reasoning about scoped capabilities, even in presence of capturing closures and objects.
For the meeting focus on sections 1 and 2, describing the overall idea of capturing types, and section 5 providing some more motivating examples. Sections 3 is the definition of the calculus, we can go through it at the meeting, but it would be good to be familiar with its syntax. A related talk about the current state of capabilities: [Where Are We With Scala's Capabilities?, Martin Odersky](https://www.youtube.com/watch?v=AyGnDm_TwsY).

### Wednesday, 17 December 2025, 10:00 (FIT) 

- **What:** egg: Fast and extensible equality saturation by  Max Willsey, Chandrakana Nandi, Yisu Remy Wang, Oliver Flatt, Zachary Tatlock, Pavel Panchekha
- **Paper:** [https://dl.acm.org/doi/pdf/10.1145/3434304](https://dl.acm.org/doi/pdf/10.1145/3434304)
- **Where:** Room TH:A-951, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Volodymyr Plita
- **Comment:** The paper introduces practical improvements to e-graphs—such as the rebuilding algorithm and e-class analyses—that make equality saturation efficient and extensible. The work made e-graphs popular again, and connects well-established theoretical ideas with a clean, usable implementation, supported by an [open-source library](https://egraphs-good.github.io/) that has been applied in multiple PL and optimization contexts for compilers. In the end I will also briefly mention [slotted e-graphs](https://steuwer.info/files/publications/2025/PLDI-Slotted-E-Graphs.pdf) that extend the original e-graph approach by adding first-class support for bound variables, allowing α-equivalent terms to be represented and rewritten uniformly. This makes equality saturation applicable and more efficient for languages and optimizations that involve binding, something traditional e-graphs and egg handle only awkwardly or inefficiently. The main parts to read  are the introduction (section 1), then background of e-graphs (section 2) and sections 3 and 4 with the two core innovations.

### Wednesday, 26 November 2025, 10:00 (MFF) 

- **What:** Sculpin: Direct-Manipulation Transformation of JSON by Horowitz, Hayatpur, Xia and Heer
- **Paper:** [https://dl.acm.org/doi/10.1145/3746059.3747651](https://dl.acm.org/doi/10.1145/3746059.3747651) 
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Joel Jakubovic
- **Comment:** The paper presents a direct-manipulation environment for processing JSON data and building simple applications that have JSON as the back-end.
    The idea is that non-programmers can use the tool to complete tasks with JSON that would normally require programming. The paper is a nice implementation
    of the more general idea. The main parts to read are the sections describing Sculpin, i.e., Sections 3 and 4. It is useful to look at the related work
    (Section 2), fun to look at further examples (Section 5) and you can get an idea about HCI evaluation methods in Section 6.

### Wednesday, 5 November 2025, 10:00 (FIT) 

- **What:** Practical compilation of fexprs using partial evaluation by Nathan Braswell, Sharjeel Khan, Santosh Pande
- **Paper:** [https://arxiv.org/pdf/2303.12254](https://arxiv.org/pdf/2303.12254)
- **Where:** Room TH:A-951, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Michal Žáček
- **Comment:** F-Expressions have historically been eschewed in favour of plain macros due to their inefficiencies and difficulties they pose for optimization. Since then, they have been forgotten and are missing from most all current languages. Nonetheless, they remain a fascinating subject due to their composability and the possibility of returning first-classness to our metaprogramming if their performance concerns are addressed. The article aims at showing that fexprs are a practical replacement of macros, and formulates a small purely functional fexpr based Lisp, Kraken, with an online partial evaluation and compilation framework that supports first-class, partially-static-data environments and can completely optimize away fexprs that are used and written in the style of macros. Focus on sections 1 and 2 for an overview. Read the intro of section 4 to get a taste of partial evaluation for fexprs.
  
### Wednesday, 15 October 2025, 10:00 (MFF) 

- **What:** Restrictable Variants: A Simple and Practical Alternative to Extensible Variants
- **Paper:** [https://drops.dagstuhl.de/storage/00lipics/lipics-vol263-ecoop2023/LIPIcs.ECOOP.2023.17/LIPIcs.ECOOP.2023.17.pdf](https://drops.dagstuhl.de/storage/00lipics/lipics-vol263-ecoop2023/LIPIcs.ECOOP.2023.17/LIPIcs.ECOOP.2023.17.pdf)
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Tomas Petricek
- **Comment:** Restrictable variants is an interesting language feature in the Flix programming language.
    It makes it possible to annotate algebraic data types (unions) to restrict what cases it can have,
    which is useful for example when writing a multi-pass compiler. The paper describes the feature and the
    theory behind it.
    For the meeting, focus on  sections 1, 2, 5 and 6 - this provides a nice overview of the idea and the design space.
    Section 3 gets theoretical. Have a look and we can try to get through some of the formalism at the meeting!

### Wednesday, 24 September 2025, 10:00 (FIT) 

- **What:** Introduction to the reading group, then _No Silver Bullet -- Essence and Accident in Software Engineering --_ by Frederick P. Brooks, then a surprise article...
- **Paper:** [https://www.cs.unc.edu/techreports/86-020.pdf](https://www.cs.unc.edu/techreports/86-020.pdf)
- **Where:** Room TH:A-951, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Pierre Donat-Bouillud, Filip Křikava
- **Comment:** 

### Wednesday, 10 September 2025, 10:00 (MFF) 

- **What:** Covariance and Controvariance: a fresh look at an old issue, Castagna
- **Paper:** [https://www.irif.fr/~gc/papers/covcon-again.pdf](https://www.irif.fr/~gc/papers/covcon-again.pdf)
- **Where:** S8 (1st floor), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Mickael Laurent
- **Comment:** The goal is to have a tutorial about set-theoretical types. The article is a good introduction to set-theoretic types, which focuses on implementation while most other works only give a mathematical definition.
In particular, we may focus on section 4: Type algorithms for the language designer, which introduces the algorithm to decide subtyping using an interesting data structure (Binary Decision Diagram) that is used to represent logic formulas.
A related article about set-theoretic types: [https://www.irif.fr/~gc/papers/set-theoretic-types-2022.pdf](https://www.irif.fr/~gc/papers/set-theoretic-types-2022.pdf). 


### Wednesday, 11 June 2025, 10:00 (MFF) 

- **What:** Deegen: A JIT-Capable VM Generator for Dynamic Languages
- **Paper:** [https://arxiv.org/pdf/2411.10559](https://arxiv.org/pdf/2411.11469)
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/))
- **Who:** Filip Křikava 
- **Comment:** Building a high-performance JIT-capable VM for a dynamic language has traditionally required a tremendous amount of time, money, and expertise. The article presents Deegen, a meta-compiler that allows users to generate a high-performance JIT-capable VM for their own language at an engineering cost similar to writing a simple interpreter. Deegen takes in the execution semantics of the bytecodes implemented as C++ functions, and automatically generates a two-tier VM execution engine with a state-of-the-art interpreter, a state-of-the-art baseline JIT, and the tier-switching logic that connects them into a self-adaptive system.  They implement LuaJIT Remake (LJR), a standard-compliant Lua 5.1 VM, using Deegen. Across 44 benchmarks, LJR's interpreter is on average 179% faster than the official PUC Lua interpreter, and 31% faster than LuaJIT's interpreter. 


### Wednesday, 21 May 2025, 10:00 (FIT) 

- **What:** Partial Evaluation, Whole-Program Compilation. Or, We have a Compiler at Home
- **Paper:** https://arxiv.org/pdf/2411.10559
- **Where:** Room T9:301, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Pierre Donat-Bouillud
- **Comment:** The article shows a quick and effective way to get a compiler from an interpreter. This is an application of the 1st Futamura projection. However, this approach does not require a heavily specialized interpreter and can reuse a nearly unmodified interpreter body from an already existing one. They show 2 case studies for
  Javascript and Lua interpreters compiled to WASM. I recommend to skim the paper, at least looking at section 3  and one of the case studies. 

### Wednesday, 23 April 2025, 10:00 (MFF) 

- **What:** MyWebstrates: Webstrates as Local-first Software
- **Paper:** https://telecom-paris.hal.science/hal-04700748v1/file/klokmose24-uist.pdf
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/
- **Who:** Tomas Petricek
- **Comment:** Webstrates is a "computational medium" that makes it possible to create programs in a way that makes it easy to share them, modify them and collaborate around them. The paper presents an implementation of WebStrates that does not depend on a single server, but uses distributed peer-to-peer architecture based on the "local-first software" principles and is implemented based on the CRDT technology. This is a relatively light-weight paper that can be read as a whole. It is an interesting example of applying human-computer interaction research methods to a programming systems problem. I'd recommend skim-reading the whole paper - and reading parts that catch your attention in detail.
  
### Wednesday, 2 April 2025, 10:00 (FIT) 

- **What:** The Design Principles of the Elixir Type System
- **Paper:** https://arxiv.org/pdf/2306.06391
- **Where:** Room T9:301, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Thanks to Filip Říha for volunteering!
- **Comment:** This paper presents a new gradual type system for Elixir based on set-theoretic types. Elixir is a functional programming language based on the BEAM virtual machine (the VM of Erlang) used to build concurrent and fault-tolerant systems. A type system for this otherwise dynamic language aims to bring all of the static safety of types, not unlike what TypeScript is for JavaScript. However, unlike TypeScript, it is sound and does not introduce runtime checks in the code. Instead, it leverages type guards and pattern matches written by the programmer, a typical pattern in Elixir code. The paper is very practically oriented, showing why certain features were chosen for the type system and their usage, while it reserves very little space for formalization. I suggest reading section 2, an overview of the type system, and also section 3, which highlights some of the additions that the Elixir type system brings to the set-theoretical type theory (section 3.3 can be skipped, as it delves exhaustively into typing the Elixir records and maps).

### Wednesday, 12 March 2025, 10:00 (MFF)

- **What:** Stream Types
- **Paper:** https://dl.acm.org/doi/10.1145/3656434
- **Where:** Room S510 (5th floor), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/cs/prakticke-informace/plan-budovy))
- **Who:** Thanks to Vít Šefl for volunteering!
- **Comment:** The paper presents a static type system for tracking information about streams of data in stream-based programming. It can capture "both complex temporal patterns and deterministic parallel processing". Streams are common data types in various reactive systems, user interfaces and signal processing, so it is interesting to see how to exactly capture what is going on! We will probably mostly focus on sections 1-3, so try to read those. It may be interesting to also talk about examples in section 5.2.

### Wednesday, 19 February 2025, 10:00 (FIT)

- **What:** Retrofitting effect handlers onto OCaml
- **Paper:** https://arxiv.org/pdf/2104.00250
- **Where:** Room T9:301, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Thanks to Mickael Laurent for volunteering!
- **Comment:** The article describes an actual implementation of effects on a mainstream language, which did not support them before. The retrofitting approach is interesting in a PL design perspective: how do we evolve PL languages while maintaining backward and forward compatibility? 
   Read at least sections 1-3 for the context and possibly the evaluation part (section 6). I will start by an introduction to algebraic effects.

### Wednesday, 29 January 2025, 10:00 (MFF)

- **What:** Reclaiming the Unexplored in Hybrid Visual Programming
- **Paper:** https://michael.homer.nz/Publications/Onward2024/ReclaimingUnexplored-Homer2024.pdf
- **Where:** Room S6 (2nd floor), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/cs/prakticke-informace/plan-budovy))
- **Who:** Thanks to Joel Jakubovic for volunteering!
- **Comment:** The paper argues that we should do more work to explore visual representation of programs and visual programming.
   This is a short and readable paper and so I suggest looking at most of it in advance (sections 1-4). You can also
   experiment with the web-based demos available at: https://djel.org


### Wednesday, 8 January 2025, 10:00 (FIT)

- **What:** Syntax and Semantics of Dependent Types
- **Paper:** https://www.cs.uoregon.edu/research/summerschool/summer14/rwh_notes/ssdt.pdf
- **Where:** Room T9:364b, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Thanks to Ondřej Kubánek for volunteering!
- **Comment:** This is a dense paper, but we can use it as a starting point for taking the next step
  towards making sense of dependent types! Ondřej volunteered to start with a 30 minute presentation,
  so this will be more of an introduction to the topic. It is still a good idea to look at sections 1 and
  2 of the paper to know what to expect!

### Wednesday, 18 December, 10:00 (MFF)

- **What:** Copy-and-patch compilation: a fast compilation algorithm for high-level languages and bytecode
- **Paper:** [https://webspace.science.uu.nl/~swier004/publications/2023-icfp.pdf](https://arxiv.org/pdf/2011.13127)
- **Where:** S204 (corridor in front of), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/cs/prakticke-informace/plan-budovy))
- **Comment:** A paper about an extremely fast compilation technique that produces good quality code (and is also
  used in Python 3.13!) The core ideas are described in sections 2, 3 and 4, so make sure to read those. We
  will likely also want to look at the evaluation results in section 5 and 6 (but you can skim the text there).

### Wednesday, 27 November, 10:00 (FIT)

- **What:** Grokking the Sequent Calculus
- **Paper:** https://arxiv.org/pdf/2406.14719
- **Where:** Room T9:364b, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Thanks to Maya Mückenschnabel for volunteering!
- **Comment:** A paper that presents the sequent calculus as a compilation target for "compiler hackers". This is
   written as a tutorial paper and it is probably best to read at least sections 1 and 2 in some details.
   For the rest, look at the first few paragraphs of each section to get a sense of what it's about.

### Wednesday, 6 November, 10:00 (MFF)

- **What:** FP<sup>2</sup>: Fully in-Place Functional Programming
- **Paper:** https://webspace.science.uu.nl/~swier004/publications/2023-icfp.pdf
- **Where:** Room S510 (5th floor), Malostranské nám. 25 (see a [map](https://www.mff.cuni.cz/en/internal-affairs/buildings-and-campuses/mala-strana) and a [building plan](https://cs.mff.cuni.cz/cs/prakticke-informace/plan-budovy))
- **Who:** Thanks to Jaromír Procházka for volunteering!
- **Comment:** The paper describes a subset of a functional langauge where programs can be executed without
  any memory allocation. Read section 1, which provides a nice overview of the language. We will certainly want
  to understand the calculus and well-formedness rules in section 2.1 and 2.2. It may be also interesting to look
  briefly at some of the algorithms in section 3 and 4. 

### Wednesday, 9 October, 10:00 (FIT)

- **What:** Type-Level Computations for Ruby Libraries
- **Paper:** https://arxiv.org/abs/1904.03521
- **Where:** Room T9:364b, Thákurova 9, Praha 6 (see a [guide](https://help.fit.cvut.cz/rooms/index.html) and a [map](https://help.fit.cvut.cz/rooms/map.html#t9-3))
- **Who:** Tomas Petricek, Pierre Donat-Bouillud
- **Comment:** An interesting perspective on what "types" can mean for dynamic programming languages.
  Read at least sections 2 and 3, which are accessible and provide nice overview. We can then try to
  read some of the formalism in section 4 or try to look at the evaluation in section 5. You do not
  need to read sections 4 and 5 in detail, but try to skim them to see what to find there!

## :scroll: Paper Archives and Ideas

* In previous years, the group was organised using a [huge Google Doc](https://docs.google.com/document/d/1sz3G_62GRTERmxXcnczZqGLB1vT_W5dAUewKAMwpKT0/edit?usp=sharing) (remarkably, nobody accidentally deleted it). Check it out for papers we've read in the past.
* Please share your paper ideas (and volunteer to present a paper) [using Github Issues in this repository](https://github.com/prgprg-org/reading-group/issues).


