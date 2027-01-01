---
layout: home
list_title: ' '
---

![equidistant](equidistant.png){: style="float: left; margin-right: 1em;" width="250"}
## New ways to construct solutions to interesting problems.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
**November 12, 2026**: There is a wide gap between upper and lower bounds on the maximum number of Mutually Orthogonal Latin Squares (MOLS) that can be constructed, for non-prime-power orders.  It remains quite unclear whether our current constructions of sets of MOLS are anywhere close to optimal.  This work makes substantial incremental progress on constructing new sets of MOLS to improve lower bounds for small orders.

C.D. Rosin. (November 2026) "Improved Lower Bounds for Mutually Orthogonal Latin Squares (MOLS) at 33 Orders." [https://arxiv.org/pdf/2611.16299](https://arxiv.org/pdf/2611.16299). [https://github.com/Constructive-Codes/MOLS](https://github.com/Constructive-Codes/MOLS).

**July 30, 2026**: N. Itty, C.D. Rosin, C. Carstensen, D. Reichman. (July 2026) "Improved lower bounds for the Shannon capacity of odd cycles." [https://arxiv.org/pdf/2607.21517](https://arxiv.org/pdf/2607.21517)

**March 2, 2026**: New constant weight binary codes, constructed by two heuristics created by [CPro1](https://github.com/Constructive-Codes/CPro1).  One of the heuristics is a novel greedy approach based on distance histograms.    

C.D. Rosin. (March 2026) "Automated Discovery of Improved Constant Weight Binary Codes." [https://arxiv.org/pdf/2603.00174](https://arxiv.org/pdf/2603.00174)

**Feb. 19, 2026**: [CPro1](https://github.com/Constructive-Codes/CPro1) aided in the construction of a set of 8 hyperplanes that together slice every edge of the 10-dimensional hypercube, yielding the first improvement in the upper bound for hypercube edge slicing since 1971.  

D. Soiffer, N. Itty, C.D. Rosin, B. Bruell, M. DiCicco, G.N. Sárközy, R. Offstein, D. Reichman. (Feb. 2026) "Improved Upper Bounds for Slicing the Hypercube." [https://arxiv.org/pdf/2602.16807](https://arxiv.org/pdf/2602.16807)

**Dec. 3, 2025**: Presenting results at the MATH-AI Workshop at NeurIPS 2025:

Rosin, C.D. (Dec. 2025) "LLM-Generated Search Heuristics Can Solve Open Instances of Combinatorial Design Problems." [MATH-AI Workshop at NeurIPS 2025](https://openreview.net/forum?id=WlXSZiqcbH)

This is an updated brief workshop paper that summarizes the results in the preprints below.

**May 29, 2025**: New results using [CPro1](https://github.com/Constructive-Codes/CPro1) with reasoning models:

Rosin, C.D. (May 2025) "Using Reasoning Models to Generate Search Heuristics that Solve Open Instances of Combinatorial Design Problems." [https://arxiv.org/pdf/2505.23881](https://arxiv.org/pdf/2505.23881)

Running CPro1 with reasoning model o3-mini-high on 4 combinatorial design problems from Feb. 2025 publications, CPro1 resolves open instances for 3 of them.  CPro1 also finds new Deletion Codes, and solves additional open instances of the Handbook of Combinatorial Designs problems from January 2025 (below).

**Jan. 29, 2025**: The [Handbook of Combinatorial Designs](https://www.taylorfrancis.com/books/edit/10.1201/9781420010541/handbook-combinatorial-designs-jeffrey-dinitz-charles-colbourn) is an extensive catalog of different types of combinatorial designs: [Balanced Incomplete Block Designs](https://en.wikipedia.org/wiki/Block_design), [Costas Arrays](https://en.wikipedia.org/wiki/Costas_array), [Weighing Matrices](https://en.wikipedia.org/wiki/Weighing_matrix), etc.  For many of these, it lists open instances of the *existence problem*: given a set of parameters describing the design, does a solution exist with these parameters that meets the constraints required by this type of combinatorial design?  These are beautiful problems, with simple constraints and instances that are described by just a few numbers (e.g. size).

The protocol [CPro1](https://github.com/Constructive-Codes/CPro1) uses an LLM to generate code that attempts to construct solutions to instances of combinatorial design existence problems.  For each problem, it generates and tunes 1000 candidate programs -- enough to experiment with a variety of techniques and variations.  Testing it on 16 different types of combinatorial designs from the Handbook, it is able to resolve small open instances for 6 of them.

Rosin, C.D. (Jan. 2025) "Using Code Generation to Solve Open Instances of Combinatorial Design Problems." [https://arxiv.org/abs/2501.17725](https://arxiv.org/abs/2501.17725)<br><br>
On GitHub: [Code and Result Files](https://github.com/Constructive-Codes/CPro1)
<br>





