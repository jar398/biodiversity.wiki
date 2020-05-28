I'm trying out this term, 'taxon reference'...

OK, a 'reference' or bibliographic reference refers to a publication or 'work' of some kind: article, book, book chapter, poem, etc.  I would include database snapshots as things one can refer to bibliographically.  The purpose of a reference is to allow a reader to deepen their understand of the work that is doing the referring, to check and reproduce calculations and analyses, and so on.  So a reference can't be to anything subject to update; it has to be a snapshot, since otherwise conclusions drawn using it will change over time, and a reader could easily become confused.

A 'taxon reference' ... well hmm maybe 'taxon description reference' is better, but it's too long... is simply a bibliographic reference paired with a string (taxonomic name) that occurs in that reference.  (Mathematics has 'pointed set', a pair of a set and a point in the set, which is similar.)

If one finds the work referenced by the bibliographic reference part of a taxonomic reference, one should find in it the name singled out by the taxon reference.  If one reads (interprets) the work, one should get an idea of a taxon that the work designates by that name.

So it's sort of a double indirection.  The taxon reference refers to a work, and the work refers to a taxon.

I'm not sure how to best write a taxon reference, and I'm not sure there should be a standard.  Generally speaking one says '(name) sec. (publication)' where name is a taxonomic name and publication is some designator for a publication (usually an article or monograph).

In a database, one might have a table of taxon references with foreign keys for publications; or the reference might just be represented using two columns in some other table.  The publications could form another table containing DOIs and/or conventional author/title/publisher/year information.

## Choice of term

A string paired with a bibliographic reference is much more general than a taxon reference, and not substantially different.  So perhaps 'taxon reference' is more specific than it should be.  One could have a geographic reference, for example, consisting of a string (geographic name) and a work (perhaps a map from a particular date).

I'm not sure exactly what a '[taxon name usage](https://github.com/tdwg/tnc/issues/1)' is supposed to be but I think it is similar. I'm hesitant to use this term because I'm not talking about any 'usage' of the taxon name, I am talking about a work that contains the name. 'Taxon concept' or 'taxonomic concept' is also similar, to the extent it refers to a bibliographic entity and not a natural one, but this is not how people use that word most of the time.

Of course a 'taxon reference' is easily confused with a '[[taxon]]' because most of the time a taxon reference describes a taxon.  However, many different 'taxon references' might describe the same taxon, so the two cannot be the same.  To mix them up would be a classic use/mention confusion.