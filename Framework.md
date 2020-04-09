or terminology or ontology.  Not a proposed data vocabulary.

The responsibility for the 'taxon concept' train wreck can be described either as a failure of the nomenclatural system (the rules require people to change the meanings of names) or of its foolish users (people are using names without citing their source).  The nomenclatural system is a lost cause because the literature is already polluted with bad practice, so the proposal is to create a new machine-readable system of nomenclature that simply pairs traditional nomenclature with a citation.  That doesn't sound too hard, right?

There is a second train wreck which it the inability of the community to agree on how to even talk about this problem.  The reason for this is pervasive, persistent, unconscious use/mention confusion.  Machine reasoners of all sort have great difficulty with this and other kinds of metonymy, so if we want to create and use such tools we have to simply stop getting confused in this way.  New vocabulary might help, I don't know.  Activism might help but I've found most people don't want to learn anything new (e.g. model theory) or pick up anyone else's (i.e. my) technical suggestions.

**Name**: the ordinary language meaning of this word, generalized to include any kind of designating token or phrase.  There are cases where different names are spelled and/or pronounced the same way but differ due to independent origins.  A name is similar to a pronoun in that multiple entities can have the same name (e.g. there are many people named 'Alice').  Examples: 'George Washington', 'Cesium', 'ocelot', 'Pan sp. WO2005014654'  

**Scientific name**: A name formulated according to some consensus system of nomenclature (such as [the 4th edition of the ICZN code](https://www.iczn.org/the-code/the-international-code-of-zoological-nomenclature/the-code-online/)), or to a good faith attempt to follow some such system. It may have parts, a rank, an author, and/or a place and date of publication.  In the biodiversity context, by tradition, only names of groups of organisms or taxa (see below) are considered 'scientific names'. Example: 'Eutetrapha ocelota (Bates, 1873)' _TBD: see what the [Darwin Core spec](http://rs.tdwg.org/version/dwc/2015-03-27.htm) says about this term._  Example: there are three different scientific names that are spelled _Lawsonia_, but only one spelled _Lawsonia Linnaeus, 1753_.

**Source**: A textual source of information; most usefully we will be talking about a published article, monograph, book, or publicly archived database. The important thing is that it can't change; e.g. if a database is involved, something is a source (in the present sense) only if it is a snapshot reflecting the state of the database at a particular time.  _sometimes 'resource', which term is better?_

**Organism**: As used here, an individual biological organism or specimen, living or dead, past, present or future, whether captured or not, and whether observed or not. _TBD: compare with any current vocabularies that use this word?_

**Taxonomic group**: A collection or grouping of organisms possessing common features, typically a supposed evolutionary commonality. The identity of a taxonomic group is  ‘extensional’, i.e. it depends only on which organisms belong to it (at any given time), not on whether it has been observed by any human being or what anyone has said about it. (This is in contrast with, say, a social club or taxon, whose membership is often changed by speech acts.) Example: protists form a taxonomic group, even though the group is polyphyletic, because at the time the name was coined their relationships were not known. Example: mangroves are not a taxonomic group, because the group reflects convergent morphology, not a common origin.

**Taxonomic name**: A name used in relation to biological taxonomy for a taxonomic group or related entity (such as a 'taxon' or 'circumscription').  Often a scientific name, but may a common name or ad hoc name such as "Pan sp. WO2005014654".  _TBD: see what the Darwin Core spec says about this term._

**Taxonomic name usage (TNU**): The usage, i.e. pattern of use, of a taxonomic name according to a particular source; the way the source seems to be using it (as opposed to just mentioning it).  This pattern will imply something about how this source 'believes' the taxonomic name should, or shouldn't, be applied to any given organism.

**Applies**: A TNU applies to an organism if a competent biologist, on reading and understanding the TNU's source, would say that the source implies that the 
organism can or should be determined to belong to the entity (maybe a group, taxon, or circumscription but let's not stick our necks out) associated with the name. When the source is unclear, judging whether a TNU applies may be a matter of how someone interprets the source, or might depend on the current state of scientific knowledge, but it should never be a matter of opinion or revision (we cannot go back and change the source).

**Extension (of a TNU)**: This is the semiotic relationship between a TNU and a taxonomic group. A taxonomic group G is the extension of the TNU if it is all the organisms that the TNU applies to (see above). To the extent the source is vague, incomplete, or unverifiable it will be difficult to know what its extension is supposed to be; that implies semantic risk but does not mean it is always a lost cause to talk about the TNU or the group. 

I'd like to take a liberty and allow a taxonomic group's extension (membership) change over time, as the group naturally evolves, colonizes, goes extinct, and so on. This extends the philosophical sense of 'extension'. However, an organism never leaves a taxonomic group while it is alive. _This desire may be at odds with what I say about 'living or dead'; think about this_

**Circumscription**: This is used variously to mean an act of designating a boundary or distinction, a written record describing such an act, or an entity that has been circumscribed (in this case, a group or extension).  Because of the confusion I'm avoiding the term.

_The thing everyone gets hung up on is whether the extension exists before it is described / circumscribed.  This is like asking whether a large random number exists before it is generated.  I would say, maybe it does and maybe it doesn't. If the only (interesting, coherent, inherent, distinguishing) property of the thing is that it is what is circumscribed, then maybe it didn't exist - it's "not a thing".  But if it had such properties before the circumscription, then it did.  This is the central question of ontology, and IMO it is so far unanswered._

**Taxon**: We are not using this term because it has been applied [inconsistently and confusingly](https://doi.org/10.2307/1217460) in the past, sometimes meaning something similar to “name” and sometimes meaning something similar to “taxonomic group”.

**Taxon concept**: We are not using this term, which has been applied inconsistently.  In the [TCS User Guide](https://github.com/tdwg/tcs/blob/master/TCS101), it is defined as “a name plus a description of a taxon”, making it similar to a description of a “taxonomic name usage”. Elsewhere, however, it's used similarly to what we call “taxonomic group”.  The word "concept" is also [out of place](http://ontology.buffalo.edu/bfo/BeyondConcepts.pdf) in a discipline concerned with biodiversity and its literature, not the human mind.

It's worth reviewing past discussions that use the phrase 'taxon concept', e.g. [here](https://www.idigbio.org/wiki/index.php/Taxon_concept_discussion)

## Discussion

If there is a way to refer to (cite) the source, then we can specify a TNU using a name and a reference (to the source).  Typically in a table for data exchange we would have local identifiers for TNUs, and a TNU table giving the name, the source reference, and any other information of interest for purposes of the data set.

As far as I can tell a local identifier for a TNU is the same kind of thing as would go in a `taxonID` (or `http://rs.tdwg.org/dwc/terms/taxonID` column in a table that has Darwin Core headings.

The information in the TNU table could include biological information about the extension, with the proviso that the biological information is understood as being about the extension and not about the TNU or its metadata. In a formal univocal context such as RDF or OWL, separate identifiers (URIs or blank nodes) would have to be used to distinguish the two.

The same goes for other tables in the data set. E.g. a table giving RCC-5 relationships (containtment, equality, disjointness of extensions) could use local TNU identifiers (keys to the TNU table) to indicate the extensions, with the understanding that the RCC-5 relationship holds between the extensions, not between the TNUs.  If this were attempted as a 'triple' in RDF we would need a property between TNUs defined as a chain of has-TNU o rcc5 o has-extension.

Sometimes the source for a TNU is unrecorded, and sometimes the source is the data set itself (it contains adequate information to specify an extension, or so we hope the author believes).  In this case - well we could maybe interpret a null entry, or the absence of a reference column, as saying that the TNU we mean is one with the given name and the current source as its source.