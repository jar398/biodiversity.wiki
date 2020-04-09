Taxon names and concepts interest group - what is it?  What has it done / decided?

## TDWG process

[TDWG process](https://www.tdwg.org/about/process/) - says 1. EC has to approve charter, 2. IG has to submit annual reports to EC, 3. IG has to create task forces to create 'products'

Dimitris Koureas is convener of identifiers task group, Aug 2018; I did not express interest (or did I?) at the time; I think this is about the GUID applicability statement, which I complained about numerous times.

JAR joined TDWG TAG in Oct 2017.

## Interest group process

[Main TNC page on TDWG web site](https://www.tdwg.org/community/tnc/) - undated but shows Niels as convener.  No link to charter or information on current status.

[TCN github repository](https://github.com/tdwg/tnc)

[Charter](https://github.com/tdwg/tnc/blob/master/charter.md) - whether draft or approved, I don't know

An interest group of this name was [mentioned in 2015](https://github.com/tdwg/infrastructure/issues/8#issuecomment-124527801) with Rich Pyle as convener.  Does that mean the group already has a charter and annual reports?

## Technical discussion

[Issue 1 = Taxon, Taxon Concept and Taxon Name Usage: definitions and relationships](https://github.com/tdwg/tnc/issues/1) opened Aug 2018 closed Oct 2018

[Meeting notes](https://github.com/tdwg/tnc/wiki) starting November 2018

## Uninformed speculation

It looks like this should be very simple. TNU is a straightforward idea. There are two options for employing the idea:

Since TNUs and their extensions are in 1-1 correspondence we don't strictly need separate identifiers or files for the two; but I hesitate to say this since from an ontology point of view they are very different.

Anyhow in a DwCA there is likely to be a file 'taxa.txt' (the name varies) whose primary key is a 'taxonID' and one of whose columns is some kind of name.  We can take each taxonID to designate a TNU with that name.  The 'according to' source of the TNU could be the DwCA itself by default, or, as we prefer (that's the whole point), could be given explicitly.

So the main recommendation, I think, is: add an 'according to' column to the TNU ('taxon') list of the DwCA; put local reference ids in that column; and add a new table keyed by reference id, giving information to help someone identify and find the source.

## Ontology

**Name**: the ordinary language meaning of this word, generalized to include any kind of designating token or phrase.  Examples: 'George Washington', 'ocelot', 'Pan sp. WO2005014654'

**Scientific name**: A name formulated according to some consensus system of nomenclature (such as an ICZN code), or in a good faith attempt to follow some such system. It may have parts, a rank, an author, and/or a place and date of publication.  In the biodiversity context, by tradition, only taxonomic names are considered 'scientific names'. Example: 'Eutetrapha ocelota (Bates, 1873)' TBD: see what the Darwin Core spec says about this term.

**Source**: A public textual source of information, ideally a published article, monograph, book, or an archived database.

**Organism**: As used here, an individual biological organism or specimen, living or dead, past, present or future, whether captured or not, and whether observed or not. TBD: compare with any current vocabularies that use this word?

**Taxonomic group**: A collection or grouping of organisms possessing common features, typically a supposed evolutionary commonality. The identity of a taxonomic group is  ‘extensional’, i.e. it depends only on which organisms belong to it (at any given time), not on whether it has been observed by any human being or what anyone has said about it. (This is in contrast with, say, a social club, whose membership is often determined by speech acts.)

**Taxonomic name**: A name used in relation to biological taxonomy for a taxonomic group or related entity (such as a 'taxon' or 'circumscription').  Often a scientific name, but may a common name or ad hoc name such as "Pan sp. WO2005014654".  TBD: see what the Darwin Core spec says about this term.

**Taxonomic name usage (TNU**): The legitimate usage, or pattern of use, of a taxonomic name according to a particular source.  This pattern will imply something about how this source believes the taxonomic name should be applied to organisms.

**Extension (of a TNU)**: This is the semiotic relationship between a TNU and a taxonomic group. A taxonomic group G is the extension of the TNU of name N in source S if an organism being in G means that N, as understood according to S, applies to that organism. To the extent the source is vague, incomplete, or unverifiable it will be difficult to know what its extension is. When the source is unclear, judging membership in an extension may be a matter of how someone interprets the source, or might depend on the current state of scientific knowledge, but it should never be a matter of opinion or revision.

**Taxon**: We are not using this term because it has been applied inconsistently and confusingly in the past, sometimes meaning something similar to “name” and sometimes meaning something similar to “taxonomic group”.
Taxon concept: We are not using this term, which has been applied inconsistently.  In the TCS user guide, it is defined as “a name plus a description of a taxon”, making it similar to “taxonomic name usage”. Other sources, however, use it similarly to what we call “taxonomic group”.

