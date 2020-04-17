## TL;DR

CSV + JSON + ZIP

## Introduction

I work in many different programming languages and with people of varying background and experience.  Collaboration depends on one person's program writing information in a form that can be used by someone else's program.  So, there must be agreement on the format to be used in each communication scenario.

I think a format mostly wants to be "fun".  It should be easy to use in throw-away hacky scripts in any common language: unix shell, python, lisp, etc.  The goal is to encourage play, doing fun little projects with information without having to worry about "engineering" or lots of startup overhead.  That is how I'm judging various formats below.

The scope of this discussion is mainly 'data', not 'program'.

## Handed down

If you have to work with someone else's program and can't influence their choice of file format, then obviously you have to read and/or write their format(s).

Sometimes it might make sense to use such formats internally to a project, but only if it's a good format, can be supported in all your system components, and is general enough for internal use.

## CSV

For information that can naturally be presented as tabular, CSV has a lot of advantages.

It is directly supported by many important tools, notably Libre Office, Excel, Python, and Ruby.  (I bet R, Julia, Clojure, etc. as well.)  I love the fact that I can load CSV files into any spreadsheet program and play with it there.

Unix `cut` and `join` work with CSV if there are no quoted fields.

It is pretty easy to write new parsers and generators for CSV, although handling double quotes is slightly painful.  E.g. I wrote a CSV parser for Java once.

## TSV

TSV (tab-separated values) doesn't have CVS' quoting problem when a field contains a comma, and sometimes it's easier for a human to read.  However: (1) I find that the computer-naive don't have any concept of what a tab character is, and cannot be taught that it is different from a bunch of spaces; so TSV can be very confusing for them. (2) My experiences is that overall, more tools understand (and generate) CSV than TSV.

## JSON

This is good for non-tabular information.  It is simple and ubiquitous, with easy to use libraries built in to many programming languages.  It is fun to use, and ideal for quick hacks.

JSON used to have the merit of being a Javascript subset by I understand this is no longer strictly the case?  But it's pretty close.

Writing a parser is not very difficult, although trickier than writing one for CSV.

## YML

I've just learned about this one and it seems to have some nice features, such as being less cluttered with punctuation than JSON; so it can be much easier to read.  It is popular so I expect there are lots of libraries for it, but I don't know.

## S-expression

S-expression is the ideal content neutral format, and is older than any of the others mentioned here.  It should have taken over the world, but the world was not cooperative and it didn't.  Unlike any other format listed here, it is suitable as a notation for writing programs (part of what I mean by "content neutral").

Easier to read than JSON.  Somewhat harder to write a parser, depending on the dialect.  Standardization is an issue - different Lisp dialects have different flavors of S-expression.  You could choose a common denominator, whatever is common between, say, Scheme and Common Lisp.

## Turtle and N-triples

I like Turtle and other forms of RDF because they have a clear sentential reading: some phrases are sentences ("triples") while others are referential (terms). RDF of course has a nice theory behind it, and there is a lot stuff published in it.

There are some tools that manipulate Turtle but I don't really know what its cultural penetration is. So I shouldn't say much about it.

Turtle is complicated to parse, so if you don't have a parser library ready, it might not be a good choice.

Libraries for manipulating RDF are going to be very complicated and will likely scare away many people.

N-triples is very easy to parse, but difficult for a person to read, rather "fat" (low information density), and very well known.

## XML

XML was designed for the purpose of conveying marked-up text.  It is possible to use it for other kinds of information, but the fit is never good.  I have never understood why it became so popular for non-text purposes - probably there was just a vacuum of consensus, as JSON hadn't come along yet.

My main beef with XML, besides its complexity, is that you always have to decide whether a data part-whole relationship is going to be expressed as a property (`<foo a="z"\>`) or as a subelement (`<foo><a>z</a></foo>`).  Often it's a tossup, and often you make the choice one way only to decide later that you should have made it the other way.

## Bundles (zip / tgz)

There is no reason to stick to a single format.  In situations where a single file is needed, sets of files can be bundled into a ZIP file (`.zip`) or tarball (`.tgz`).  Tools for bundling and unbundling either format are widely distributed.

There are software libraries for manipulating zip files, with API calls that pull out or store single files.  That seems useful.  Tarballs may be harder to manipulate although it's always possible to call out to the shell to take them apart.

I find the ZIP command line program to be really clunky - this reflects its ancient origins outside of the Unix world. The arguments and flags and in fact its whole world view are totally unlike any other Unix program or any other program for that matter.  `tar` makes a lot more sense to me, and is more predictable because it's possible to understand its model of the world.

Nevertheless, most people outside software development and computer science seem to know about ZIP but not about `tar`.  For this reason alone I generally gravitate towards ZIP.

In my opinion a bundle should always contain a file list, or 'manifest', of some kind.  Presence of a standard manifest is the difference between "JAR" format (Java Archive) and raw ZIP.  But you don't need to use JAR; you can write your own manifest in one of the above formats.

A good application of bundling is the "Darwin Core Archive" format (DwCA), which packages multiple CSV or TSV files (maybe other kinds too?).  The manifest of a DwCA is a file `meta.xml` written in XML that gives metadata about each file, including metadata about each column (the kind of relationship or property expressed by the column).

# CSVW

I wanted to note the existence of the "CSVW" standard, which gives a way to provide metadata about CSV files.  I don't know much about tools to support this, but the idea is so simple that you don't really need tools beyond a JSON library.  Its purpose is to permit interpreting a CSV as RDF, but it is so straightforward that you don't need to know anything about RDF to get some value out of it.

It's very similar in flavor to DwCA manifests (DwCA predated CSVW and the two were created in different communities).