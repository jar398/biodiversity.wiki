4/17 I think I will throw this away and start over.
Refer more seriously to 'previous work' (V Senderov, N Franz).
Try an approach better grounded in what people actually do (e.g. they write letters on insect pin labels).

Rhetorical framework or terminology or ontology.  Not a proposed data vocabulary.

The responsibility for taxonomic nomenclature's train wreck - where an expert can come across a well-known, widely used, and expert-blessed designator like '_Branta canadensis_ (Linnaeus, 1758)' and have almost no idea what's intended - can be described either as a failure of the nomenclatural system (the rules _require_ people to use names inconsistently - they don't just allow it) or of its foolish users (people are using names without citing their source - what audacity).  The nomenclatural system is a lost cause because the literature is already polluted with unfortunate practice, so the TNC ('taxonomic names and concepts') group's proposal is to create a new machine-readable notational convention that simply pairs traditional nomenclature with a citation, to distinguish which of the various meanings is meant in that case.  That doesn't sound too hard, right?

There is a second train wreck, which is the inability of the people who have noticed this problem to agree on how to even talk about it.  One reason for this is pervasive, persistent, unconscious, perfectly ordinary [use/mention confusion](https://en.wikipedia.org/wiki/Haddocks%27_Eyes).  Machine reasoners of all sorts have great difficulty with use/mention and other kinds of polysemy.  If we want to create and use such tools, we have to use technical terms in a univocal way, which is to say, adhering to [Leibniz's law](https://en.wikipedia.org/wiki/Identity_of_indiscernibles) - properties associated with a word can't shift on each use of the word, as they do in ordinary natural language.  New vocabulary, or strict limitation of use of old vocabulary, is the only way to achieve univocality.  Univocal meanings have to be defended rigorously due to the powerful pull of polysemy in human discourse.

To see how difficult this is, consider the word 'contract'.  In natural language this is used to refer either to the actual abstract legal contract or "meeting of minds" between two parties, or to a signed written record that the parties agree to as expressing the contract (in the first sense).  This polysemy is so natural that nobody ever thinks about it, and it is useful in streamlining human communication.  But it will confuse most software systems.

So we have two kinds of polysemy to address at the same time: multiple meanings of taxonomic names, and multiple meanings of the words used to talk about meaning.

Some people who write taxonomic names 'nude' without a reference to disambiguate them would [say they can't be bothered](https://www.nature.com/news/taxonomy-anarchy-hampers-conservation-1.22064). But most people are probably on a spectrum where if the infrastructure made it easy enough, and if there were benefits to doing so, they might add some kind of reference. The point then is to make it easy for them to do so. Proposing some standard notation is a good start, but the notation won't take off unless it has a sound logical foundation and is explained clearly.

As a start on such a foundation, here is my attempt to sort out both polysemy problems.

**Source**: A textual source of information; most usefully we will be talking about a published article, monograph, book, or publicly archived database. The important thing is that it can't change; e.g. if a database is involved, something is a source (in the present sense) only if it is a snapshot reflecting the state of the database at a particular time.  _sometimes 'resource', which term is better?_

**Organism**: As used here, an individual biological organism or specimen, living or dead, past, present or future, whether captured or not, and whether observed or not. _TBD: compare with any current vocabularies that use this word?_

**Taxonomic group**: A collection or grouping of organisms possessing common features, typically a supposed evolutionary commonality. The identity of a taxonomic group is  ‘extensional’, i.e. it depends only on which organisms belong to it (at any given time), not on whether it has been observed by any human being or what anyone has said about it. (This is in contrast with, say, a social club or taxon, whose membership is often changed by speech acts.) Example: protists form a taxonomic group, even though the group is polyphyletic, because at the time 'Protista' was coined their relationships were not known. Example: mangroves are not a taxonomic group, because the group reflects convergent morphology, not a common origin.

**Taxonomic name**: A name or other designator used in relation to biological taxonomy for a taxonomic group or related entity (such as a 'taxon' or 'circumscription', see below).  There are cases where different names are spelled the same way but differ due to independent origins.  A taxonomic name may have different meanings in different contexts.

**Scientific name**: A taxonomic name formulated according to some consensus system of nomenclature (such as [the 4th edition of the ICZN code](https://www.iczn.org/the-code/the-international-code-of-zoological-nomenclature/the-code-online/)), or to a good faith attempt to follow some such system. It may have parts, a rank, an author, and/or a place and date of publication.  Example: 'Eutetrapha ocelota (Bates, 1873)' Example: there are three different scientific names that are spelled '_Lawsonia_' (plant, animal, bacterium), but only one spelled '_Lawsonia_ Linnaeus, 1753'. Example: 'Pan sp. WO2005014654' and 'ocelot' are taxonomic names but not scientific names.  _TBD: see what the [Darwin Core spec](http://rs.tdwg.org/version/dwc/2015-03-27.htm) says about this term._

**Taxonomic name usage (TNU**): The usage, i.e. pattern of use, of a taxonomic name within a particular source; the way the source seems to be using it.  This pattern will imply something about how this source 'believes' the taxonomic name should, or shouldn't, be applied to any given organism.  Mere mentions, e.g. talking about how other people use the word, do not qualify as uses.

**Applies**: A TNU applies to an organism if a competent biologist, on reading and understanding the TNU's source, would say that the source implies that the 
organism can or should be determined to belong to the entity (maybe a group, taxon, or circumscription but let's not stick our necks out) associated with the taxonomic name. When the source is unclear, judging whether a TNU applies may be a matter of how someone interprets the source, or might depend on the current state of scientific knowledge, but it should never be a matter of opinion or revision (we cannot go back and change the source).

**Extension (of a TNU)**: This is the semiotic relationship between a TNU and a taxonomic group. A taxonomic group G is the extension of the TNU if it is all the organisms that the TNU applies to (see above). To the extent the source is vague, incomplete, or unverifiable it will be difficult to know what its extension is supposed to be; that implies semantic risk but does not mean it is always a lost cause to talk about the TNU or the group. 

I'd like to take a liberty and allow a taxonomic group's extension (membership) change over time, as the group naturally evolves, colonizes, goes extinct, and so on. This extends the philosophical sense of 'extension'. Note that it is axiomatic that an organism never enters or leaves a taxonomic group while it is alive. _This desire may be at odds with what I say about 'living or dead'; think about this_

**Circumscription**: This is used variously to mean an act of designating a boundary or distinction, a written record describing such an act, or an entity that has been circumscribed (in this case, a taxonomic group).  Because of the confusion I'm avoiding the term.

_One thing everyone gets hung up on is whether the group exists before it is described / circumscribed.  This is like asking whether a large pseudo-random number exists before it is generated.  I would say, maybe it does and maybe it doesn't. If the only (interesting, coherent, inherent, distinguishing) property of the thing is that it is what is circumscribed, then maybe it didn't exist - it's "not a thing".  But if it had such properties before the circumscription, then it did.  This is the central question of ontology, and IMO it is so far unanswered._

**Taxon**: We are not using this term because it has been applied [inconsistently and confusingly](https://doi.org/10.2307/1217460) in the past, sometimes meaning something similar to “taxonomic name” and sometimes meaning something similar to “taxonomic group”. In practice taxonomists talk about taxa as if they are social objects governed by speech acts: a taxon can be renamed (unlike ordinary names), or one taxon can be moved into another taxon from outside of it (unlike groups), or it can be split up and "not exist any more".

**Taxon concept**: We are not using this term, which has been applied inconsistently.  In the [TCS User Guide](https://github.com/tdwg/tcs/blob/master/TCS101), it is defined as “a name plus a description of a taxon”, making it very similar to a designator for a “taxonomic name usage”. Elsewhere, however, it's used similarly to what we call “taxonomic group” (e.g. see [here](https://openbkms.blogspot.com/2016/08/)).  Another issue is that the word "concept" is also [out of place](http://ontology.buffalo.edu/bfo/BeyondConcepts.pdf) in a discipline concerned with biodiversity and its literature, not the human mind.

It's worth reviewing past discussions that use the phrase 'taxon concept', e.g. [here](https://www.idigbio.org/wiki/index.php/Taxon_concept_discussion)

## Discussion

If there is a way to refer to (cite) the source, then we can specify a TNU using a taxonomic name and a reference (to the source).  Typically in a table for data exchange we would have local identifiers for TNUs, and a TNU table giving the name, the source reference, and any other information of interest about the TNU for purposes of the data set.

As far as I can tell a local identifier for a TNU is the same kind of thing as would go in a `taxonID` (or `http://rs.tdwg.org/dwc/terms/taxonID` column in a table that uses Darwin Core headings.

The information in the TNU table could include biological information about the TNU's extension, with the proviso that the biological information is understood as being about the taxonomic group and not about the TNU or its metadata. In a formal univocal context such as RDF or OWL, separate identifiers (URIs or blank nodes) would have to be used to distinguish the two.

The same goes for other tables in the data set. E.g. a table giving RCC-5 relationships (containtment, identity, disjointness, or overlap of groups) could use local TNU identifiers (keys to the TNU table) to indicate the groups, with the understanding that the RCC-5 relationship holds between the groups, not between the TNUs.  If this were attempted as a 'triple' in RDF we would need a property between TNUs defined as a chain of is-extension-of ∘ rcc5 ∘ has-extension.

Sometimes the source for a TNU is unrecorded, and sometimes the source is the data set itself (it contains adequate information to specify a taxonomic group, or so we hope the author believes).  In this case - well we could maybe interpret a null entry, or the absence of a reference column, as saying that the TNU we mean is one with the given name and the current source as its source.

Don't confuse a TNU with a name (identifier, designator) for it; it would be easy to have two distinct identifiers or designators for the same TNU, e.g. by failing to notice that two spellings are of the same taxonomic name (maybe a misspelling or abbreviation in the source), or by failing to realize that two source references (e.g. two DOIs or author / year combinations) refer to the same source.

To do it some justice, the TNC group is interested in accomplishing more than just giving a standard way to add citations to TNU lists.  That just happens to be the aspect of its work I wanted to focus on here.

It is funny to me that the taxonomists talking about this problem, who are so good at being careful and precise in their taxonomic work, do not apply the same standards to the meta-problem.  For example, a taxonomist would never think of using a taxonomic name that doesn't have a designated type specimen, yet often when they apply technical terms, they will do so without recognizing any type "specimen" or entity for that term.  Exemplars are usually much more important than definitions or circumscriptions, and they ought to know that.

[[TNC notes]]