## Papers

### Pomsets

- [The pomset model of parallel processes: Unifying the temporal and the spatial](https://link.springer.com/chapter/10.1007/3-540-15670-4_9) - _V. Pratt (1984)_.
  - Introduction to the **pomsets** , basic definitions, examples. 

- [Pomsets with Boxes: Protection, Separation, and Locality in Concurrent Kleene Algebra](https://arxiv.org/pdf/1910.14384.pdf) - _Paul Brunet, David Pym (FSCD 2020)_. 
  - Interesting concept of **boxes over pomsets** which are used to enforce certain forms of non-interference and prohibit some interleavings. Can be useful to model various atomicity primitives.
  -  Pomset logic as a specification language for properties of programs and its relationship to **CKA**. 

- [Trade-offs in true concurrency: Pomsets and Mazurkiewicz traces](https://ecommons.cornell.edu/xmlui/bitstream/handle/1813/7063/91-1223.pdf?sequence=1) - _Bard Bloom and Marta Kwiatkowska (ICMFPS 1991)_
  - Relationship between **pomset languages** and **Mazurkiewicz traces**.

### Event Structures

- [Event Structures](https://depend.cs.uni-saarland.de/fileadmin/user_upload/depend/neuhaeusser/concurrency_seminar_2011/event_structures.pdf) - _Markus Hoffmann_. 
  - A very gentle introduction to **prime and stable event structures**. 

- [Event Structures](https://www.cl.cam.ac.uk/~gw104/Winskel1987_Chapter_EventStructures.pdf) - _Glynn Winskel (1986)_. 
  - Definition of event structures (through consistency predicate and enabling relation). 
  - Definition of **stable event structures**, motivation, examples.  
  - **Family of configurations**, **prime algebraic domains**, connection to **Scott domains**. 
  - Denotational semantics of **CCS**.  

- [Event Structure Semantics For CCS and Related Languages](https://www.cl.cam.ac.uk/~gw104/eventStructures82.pdf) - _Glynn Winskel (1983)_. 
  - General definition of event structures as a **family of configurations**. 
  - **cpo** (chain-complete partial order) on event structures. 
  - Denotational semantics of **CCS**. 

- [Bundle Event Structures and CCSP](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.64.692&rep=rep1&type=pdf) - _Rob van Glabbeek and Frits Vaandrager (CONCUR 2003)_.
  - Definition of **bundle event structures**.
  - Denotational semantics of **CCSP** (**CCS** + **CSP**). 

- [Flow models of distributed computations: event structures and nets](https://hal.inria.fr/inria-00075080/document) - _Gérard Boudol, Ilaria Castellani (1991)_.
  - **Flow event structures**, connection to prime, bundle, and stable event structures, connection to Petri Nets. 

- [Flow models of distributed computations: three equivalent semantics for CCS](http://www-sop.inria.fr/members/Ilaria.Castellani/flowmodels-infcomp94.pdf) - _Gérard Boudol, Ilaria Castellani (1994)_.

  - Denotational semantics of **CCS** in terms of **flow event structures**.

- [Global types and event structure semantics for asynchronous multiparty sessions](https://arxiv.org/pdf/2102.00865.pdf) - _Ilaria Castellani, Mariangiola Dezani-Ciancaglini, Paola Giannini (2021)_.
  - Application of **flow event structures** to **session types**.

- [Reversibility and Models for Concurrency](https://core.ac.uk/download/pdf/82065185.pdf) - _Iain Phillips, Irek Ulidowski (ENTCS 2007)_.
  - Prime event structures as a non-interleaving model for reversible computations. 
  - Definition of **prime event structures with general conflict**.

- [A Complete Theory of Deterministic Event Structures](https://ris.utwente.nl/ws/files/6126902/Concur95-de.pdf) - _Arend Rensink (CONCUR 1995)_.
  - Subclass of **deterministic prime event structures**.
  - Sound and complete equational theory for deterministic event structures (the signature of the theory is similar to **CKA**).
  - Definition of **prime event structure with consistency predicate** (dual to general conflict). 

- [Minimisation of Event Structures](https://arxiv.org/pdf/1907.07042.pdf) - _Paolo Baldan, Alessandra Raffaetà (2019)_.
  - Theory of minimization of event structures, that is construction of a minimal event structure equivalent to the original (by hereditary history preserving bisimilarity). 
  - Formal definitions of various classes of event structures: **poset**, **prime**, **asymmetric**, **bundle**, **flow**. 
  - Formal definition of **(hereditary) history preserving bisimulation**.

- [Language Inclusion for Finite Prime Event Structures](https://arxiv.org/pdf/1911.06355.pdf) - _Andreas Fellner, Thorsten Tarrach, Georg Weissenbacher (VMCAI 2020)_. 
  - Study of a word membership and language inclusion problems for finite prime event structures.
  - Application to mutation-based test case generation.

- [Conflict vs causality in event structures](https://arxiv.org/pdf/1908.08636.pdf) - _Daniele Gorla, Ivano Salvo, Adolfo Piperno (JLAMP 2021)_. 

  - Study of various types of equivalences between event structures. 
  - Definition of **elementary event structures** and **coherence spaces**.
  - Definition of various types of bisimulations: **interleaving bisimulation**, **step bisimulation**, **pomset bisimulation**, **history preserving bisimulation**.

- [Event Structure Semantics of Parallel Extrusionin the pi-calculus](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.830.982&rep=rep1&type=pdf) - _Silvia Crafa, Daniele Varacca, and Nobuko Yoshida (FSTTCS 2012)_.

  - Denotational semantics of **pi-calculus** in terms of prime event structures with bound names. 
  - Interesting insights on the modeling name (and data?) passing in event structures, might be relevant for modeling read-from relation in weak memory models.

- [Prime algebraicity](https://core.ac.uk/download/pdf/82572281.pdf) - _G. Winskel_
  - Theory of **prime algebraic domains**, its relationship to **prime event structures with consistency predicate**.

- [Domains and Event Structures for Fusions](https://arxiv.org/pdf/1701.02394.pdf) - _Paolo Baldan, Andrea Corradini, Fabio Gadducci (LICS 2017)_. 
  - Definition of **connected event structures** and **weak prime domains** which generalize stable event structures and allow to directly encode disjunctive causality. Example of application to the semantics of **pi-calculus**.

- [Denotational Causal and Operational Determinism in Event Structures](https://ris.utwente.nl/ws/portalfiles/portal/6126862/CAAP96.pdf) - _Arend Rensink (CTAP 1996)_. 
  - Definitions of **operationally deterministic event structure**, **causally deterministic event structure**, **autoconcurrency**.

- [Determinism -> (event structure isomorphism = step sequence equivalence)](http://groups.csail.mit.edu/tds/papers/Vaandrager/TCS91.pdf) - _Frits Vaandrager (TCS 1991)_. 
  - Proofs that for **operationally deterministic event structures** various equivalence relations (language, pomset, bisimulation, isomorphism) coincide. 

### Concurrent Kleene Algebra

- [Brzozowski Goes Concurrent: A Kleene Theorem for Pomset Languages](http://dagstuhl.sunsite.rwth-aachen.de/volltexte/2017/7791/pdf/LIPIcs-CONCUR-2017-25.pdf) - _T. Kappé, P. Brunet, B. Luttik, A. Silva, F. Zanasi (CONCUR 2017)_.
  - Operational and denotational model (based on series-parallel pomset languages) for the **bi-Kleene Algebra**. 
  - Kleene Theorem for weak bi-Kleene Algebra (i.e. CKA without parallel star and exchange law). 

- [On Decidability of Concurrent Kleene Algebra](https://hal.archives-ouvertes.fr/hal-01558108/document) - _Paul Brunet, Damien Pous, Georg Struth (CONCUR 2017)_
  - Yet another operational model for **bi-Kleene Algebras** based on **Petri nets**. 
  - Decidability results of equivalence and refinement checking for bi-Kleene Algebras.

### Relaxed Concurrency

- [Making Linearizability Compositional for Partially Ordered Executions](https://eprints.whiterose.ac.uk/136601/1/IFM-2018-full.pdf) - 
_Simon Doherty, Brijesh Dongol, Heike Wehrheim, John Derrick (iFM 2018)_. 
  - Defines a notion of **causal linearizability**, an adoption of *linearizability* to relaxed memory models (i.e. when there is no total order on the events of the system). Proves that causal linearizability is composable. 

- [Causal Consistency: Beyond Memory](https://core.ac.uk/download/pdf/52993336.pdf) - _Matthieu Perrin, Achour Mostefaoui, Claude Jard (PPoPP 2016)_
  - Defines **sequential consistency**, **causal consistency**, **causal convergence** **weak causal consistency**, and **pipelined conistency** with respect to (sequential) transition system. 

- [Eventual Consistency for CRDTs](http://fpl.cs.depaul.edu/jriely/papers/2018-esop.pdf) - _Radha Jagadeesan and James Riely (ESOP 2018)_ 
  - Defines validity of **conflict-free replicated datatypes** with respect to (sequential) transition system. 

- [Weak Memory Bibliography](https://gitlab.mpi-sws.org/michalis/wmbib) list

### Misc

- [Relationships between models of concurrency](https://eprints.soton.ac.uk/261948/1/REX.pdf) - _M. Nielsen, V. Sassone, G. Winskel._ ([another version](https://www.irif.fr/~mellies//mpri/mpri-ens/articles/winskel-nielsen-models-for-concurrency.pdf))
  - Very useful paper that establishes a connection between several models of concurrency: **labelled transition systems**, **asynchronous labelled transition systems**, **synchronisation trees**, **trace languages**, **Mazurkiewicz trace languages** (a.k.a **trace languages with independence relation**), **prime event structures**, **Petri nets**.

- [Deterministic Behavioural Models for Concurrency](https://core.ac.uk/download/pdf/1505438.pdf) - _V. Sassone, M. Nielsen, G. Winskel_
  - Paper establishes a connection between **deterministic event structures**, **deterministic pomset languages**, and **generalized Mazurkiewicz trace languages** (where independence relation is parametrized by a context).

## Tools

- [The SAV-Science LaTeX Package](https://gitlab.mpi-sws.org/michalis/sav-science)