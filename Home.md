Welcome to the Spectral wiki!

For now we'll use the wiki to organize the overall plan of attack, and informal explanations of the ideas involved, links, etc. *Specific tasks should be made issues*.

We want to formalize some [spectral sequences](http://ncatlab.org/nlab/show/spectral%20sequence), in particular the [Serre spectral sequence](http://ncatlab.org/nlab/show/Serre+spectral+sequence).

We get a spectral sequence from an [exact couple](http://ncatlab.org/nlab/show/exact+couple). Sometimes, we can get an exact couple from a [filtered complex](http://ncatlab.org/nlab/show/spectral+sequence+of+a+filtered+complex), and we even get two of these when we have a [double complex](http://ncatlab.org/nlab/show/spectral+sequence+of+a+double+complex).

In HoTT, Mike has described how to get spectral sequences (via exact couples) in two blog posts:

+ [What is a Spectral Sequence?](https://golem.ph.utexas.edu/category/2013/08/what_is_a_spectral_sequence.html)
+ [Spectral Sequences](http://homotopytypetheory.org/2013/08/08/spectral-sequences/)
+ [Spectral sequences in HoTT](https://ncatlab.org/homotopytypetheory/show/spectral+sequences) (this is a consolidated version the above two that includes images missing from the second one.)

Related constructions are described in Rognes' notes on [The Adams Spectral Sequence](http://folk.uio.no/rognes/papers/notes.050612.pdf) and in VII.7 of Goerss-Jardine's “Simplicial homotopy theory” (later in the “Modern Birkhäuser Classics”-version it became section IV.2).

Spectral sequence can accommodate a lot of algebraic structure. On the one hand, we can start with an exact couple in any abelian category. On the other hand, we have concrete abelian groups with extra structure: grading, module over a ring, algebra structure, etc.
#### Rough dependency graph

We'll improve this as we learn how things hang together:
![dependency graph](https://github.com/cmu-phil/Spectral/blob/master/Notes/dependency_graph.jpg)

Here's a rough sketch of where stand as of 9/2016:
 - LES of pi's of a ptd map. (check)
 - same for a map of spectra
 - exact couple from iterated sequence of maps of spectra
 - SS of an exact couple
 - iterated map of spectra corresponding to Serre SS.

#### Who is doing what:
+ Jeremy: homological algebra
+ Clive and Steve: Book, Chapter 8
+ Ulrik: Hopf fibrations (section 8.5)
+ Floris: LES for a fibration
+ Egbert: Exact couples
+ ? : Spectra and spectrification
+ ? (Floris or Ulrik): Truncated 2-quotients (thus Rezk completion, K(G,1), …)
+ You: