[Formal Methods for Reverse Engineering Gate Level Netlists - Wenchao LI](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2013/EECS-2013-222.pdf)

Presents close to a complete flow (assuming you start from a gate-level netlist, so no frontend stuff). My takeaways that didn't sound like anything I'd heard in the channel:
* Solve max. common subgraph problem by solving max. clique problem (see reference 8)
* QPF > SAT for model checking because it can deal with "side signals" better
* Signature analysis based on simulation can provide input/output correspondence

[FROSTY: A Fast Hierarchy Extractor for Industrial CMOS Circuits - Lei Yang and C.J Richard Shi](https://pdfs.semanticscholar.org/6dc0/f272afc3498ccf788dbd2e78e721be244cfa.pdf)

This paper begins with a transistor-level netlist, first extracts gates, then extracts "pseudo-gates" (flip flops, latches, anything not static CMOS) and user-defined blocks. The block extraction is done using directed graph traversal and what they call "node properties" - the algorithm is "gradual matching".

[Verification of Gate-level Arithmetic Circuits by Function Extraction](http://www.ecs.umass.edu/ece/labs/vlsicad/papers/dac-2015-comb.pdf) 

An interesting approach to verification of arithmetic/combinatorial circuits. Obviously intended for verification, but potentially useful for extraction as well. Claims to be very fast.

[Simulation Graphs for Reverse Engineering](http://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD15/papers/paper22.pdf)

The key idea of this paper is using _simulation graphs_ to identify candidate subgraphs for extraction. Basically the full SAT-based equivalence checking is not performed, instead the graph is transformed into a simulation graph which is much smaller and easier to run subgraph isomorphism testing on. Then once candidates are identified the full checking is run.

I'll be honest, I'm not completely sure I understood this paper. I'll take another look after I get some sleep.