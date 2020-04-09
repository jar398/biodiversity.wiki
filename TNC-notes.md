Taxon names and concepts interest group - what is it?  What has it done / decided?

Work in progress - I still need to review meeting minutes

## Interest group process

[Main TNC page on TDWG web site](https://www.tdwg.org/community/tnc/) - undated but shows Niels as convener.  No link to charter or information on current status.

[TCN github repository](https://github.com/tdwg/tnc)

[Charter](https://github.com/tdwg/tnc/blob/master/charter.md) - whether draft or approved, I don't know, but I assume not approved since there is an open [issue](https://github.com/tdwg/tnc/issues/12) to revise the charter

Some current work seems to have to producing a document of some kind?  But I haven't yet found out what kind, and no task group has been convened AFAICT, as would be required by the TDWG process.  But of course only IGs can convene task groups, and maybe this isn't an IG yet because the charter isn't approved and/or annual reports haven't been filed ???

An interest group of this name was [mentioned in 2015](https://github.com/tdwg/infrastructure/issues/8#issuecomment-124527801) with Rich Pyle as convener.  Does that mean the group already has a charter and annual reports?  Or did the group close and then reopen (in which case it needs a charter)?

## Technical discussion

[Issue 1 = Taxon, Taxon Concept and Taxon Name Usage: definitions and relationships](https://github.com/tdwg/tnc/issues/1) opened Aug 2018 closed Oct 2018

[Issue 48 = very long thread that I trolled](https://github.com/tdwg/tnc/issues/48)

As of 9 April 2020 there are [22 open issues](https://github.com/tdwg/tnc/issues)

[Meeting notes](https://github.com/tdwg/tnc/wiki) starting November 2018

## My 'contributions' (trolling?)

[[Framework]]

Earlier: [blog post](https://odontomachus.wordpress.com/2020/03/22/thoughts-on-taxonrelationshipassertion/)

## TDWG process

[TDWG process](https://www.tdwg.org/about/process/) - says 1. EC has to approve charter, 2. IG has to submit annual reports to EC, 3. IG has to create task forces to create 'products'

Dimitris Koureas is convener of identifiers task group, Aug 2018; I did not express interest (or did I?) at the time; I think this is about the [GUID applicability statement](https://www.tdwg.org/static/pages/standards/guid-as/tdwg_guid_applicability_statement.pdf), which I have complained about numerous times (nobody is using LSIDs but TDWG appears to still recommend them).

JAR joined TDWG TAG in Oct 2017.

## Uninformed speculation

It looks like this should be very simple. TNU is a straightforward idea and people are doing this already. TL;DR: add an 'according to' column to the TNU ('taxonID') table of each data set or Darwin Core archive (DwCA), and populate it with references to sources / authorities, either via URL or via a local identifier pointing into a references list.