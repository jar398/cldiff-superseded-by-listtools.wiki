
"Initial development of a more general data input/output format for
taxonomic hierarchies and concept relationships; utilizing formats and
concepts compatible with global biodiversity information standards."

## Introduction

Where we stand:

ASU BioKIC is internally using Euler/X format for interchange of
"concept relationships".  It looks something like this:

    taxonomy 2005 Groves_MSW3
    (Microcebus Microcebus_berthae Microcebus_griseorufus Microcebus_murinus Microcebus_myoxinus Microcebus_ravelobensis Microcebus_rufus Microcebus_sambiranensis Microcebus_tavaratra)
    (Mirza Mirza_coquereli)
    taxonomy 1993 Groves_MSW2
    (Microcebus Microcebus_coquereli Microcebus_murinus Microcebus_rufus)
    articulation 2005-1993 Groves_MSW3-Groves_MSW2
    [2005.Microcebus_berthae ! 1993.Microcebus]
    [2005.Microcebus_griseorufus < 1993.Microcebus_murinus]
    ....

A complete input to the reasoning tool consists of the two entities to be aligned (`taxonomy ...`), and an alignment i.e. a set of articulations (`articulation ...`).

Atriya has also been using an XML format for alignment exchange.

The biodiversity information formats ('standards') used by our broader community are mostly extensions of Darwin Core
and its satellite vocabularies, embedded in tables represented as TSV
or CSV and collected into Darwin Core Archive files (with RDF having limited traction).  In my opinion we
should be aiming for [DwCA form](https://github.com/gbif/ipt/wiki/DwCAHowToGuide), not only because we have tools to
process it, but because alignments as tables can be easily combined with or added to new
versions of existing artifacts and data sets, such as GBIF checklists.

I think that if we limited this problem to simply exchange of sets of
RCC-5 relationships between taxa (or taxon concepts) across data sets,
the problem would be challenging enough, and the central difficulties would be addressed.  I'll call such an exchangeable set an
"alignment".

We can't interpret an alignment without also knowing relationships
within the data sets.  Almost always a data set's taxa form either a
hierarachy or a flat list of mutually disjoint taxa.  Relationships within and
between taxa are collectively called "articulations".

## Community status quo

DwC doesn't address alignments in general, but it does provide a way to 
represent hierarchies, which is a necessary prerequisite.  DwC 
specifies how to write taxon tables with
columns relevant to hierarchy specification.  Each row stands for one taxon (taxon concept).
Multiple rows might stand for the same taxon (synonyms, either recognized as such or
not).  Each row has a taxonID, a string locally unique
within the data set for "identifying" a taxon in other rows in the
taxon table as well as in other data tables within the same data set.

DwC columns relevant to taxon
relationships within this data set include

 - Columns for various ranks (genus, family, class etc.) - declaring
   that this taxon is a subset of the indicated ancestor taxon.
 - A `parentNameUsageId` column giving the taxon id of the smallest taxon
   properly containing this one.
 - An `acceptedNameUsageId` column giving the taxon id of another taxon
   of which this one is a synonym.  The target taxon is not
   necessarily equivalent, but almost always either is equivalent to, or 
   contains, the source taxon.
 - A `taxonRank` column.  I have a hypothesis that the meaning of a 'rank'
   is that two taxa with the same 'rank' must be either identical,
   synonymous, or disjoint.

`taxonRank` is important for incomplete hierarchies, where the placement of
a group is undecided.  For example, if a taxon A with rank 'class' has
children B and C with rank 'order' and D and E with rank 'family',
this means (in GBIF at least) that D and E fall within some order of
A, which could be either B or C or some 'new' order with no taxon id
in the data set.  Sometimes instead of a broken rank chain from A to D
and E there is an intermediate pseudo-taxon ("unclassified", "incertae
sedis", or similar) to gather inferior taxa with only partial
placement.  This kind of partial information, sometimes called an
'incertae sedis' designation, plays an important role in the
development of hierarchies.  The representation in GBIF and similar
aggregators is natural; it makes use of 'parent' and 'rank' which are
already present for other purposes.  Representation in Euler/X is
possible but has to be done using explicit articulations rather than
use of the more concise hierarchy syntax.

Those involved in DwC probably believe that DwC is adequate for
representation of hierarchies.  However without a normative statement
of the semantics of ranks - saying basically what I say above, which
is my belief about how practitioners unconsciously think about ranks
in DwC, and what they do in practice almost always, if not always -
this status will always be at risk.


## Taxon Names and Concepts discussion

There is a TDWG interest group ("Taxon Names and Concepts", or TNC IG)
that has been talking about ways to represent RCC-5 relationships, but
it currently has no specific plans for publishing any recommendation
for doing so.  It is in the process of chartering a working group to
revise the Taxon Concept Schema (TCS 1.01), but this schema has no
provision for RCC-5 relationships.  As the group will be preoccupied
with TCS 2 for quite a while I don't expect much progress on
relationships, but I have raised this question (9/1/2020) and am eager to be
proven wrong.

## Issues in designing an exchange format

Alignment exchange seeks to tell people how taxa in one external data
source, call is D1, relate to those in another, say D2.  In the
typical scenario we do not control D1 or D2; they are artifacts
published as, say, DwC archives (e.g. GBIF checklists).  

Suppose X is
an alignment artifact - a document, data table, data set etc. - having
the purpose of relating D1 taxa to D2 taxa.  X must contain statements of
relationships in terms of taxonID values found in D1 and D2.  A simple
representation would be a table with columns for taxon in D1, taxon in
D2, and the posited relationship between them (an RCC-5 relationship).

To be unambiguous there must be some convention or mechanism that can
cope with taxonID value conflicts, because the same taxonID value
might be used with different meanings in D1 and D2.  There are many
possible technical approaches to this representation problem,
providing plenty of opportunity for pet-theory lobbying and
argumentation.  Here are some:

 1. Insist on global coordination between data sets to avoid
 conflicts.  - This is the approach taken with the semantic web, GUID-based systems, and (I think?) TCS 1.01, but it
 would be horrible - no one would do it right, everyone would get
 confused, no one would know how to 'resolve' the ids.  IMO the
 status quo of local ids would in the long be much more inclusive and
 more reliable, since it can be used by ordinary programmers, and
 biologists with minimal programming or spreadsheet skill.

 1. Assume that only two data sets are at play in the entire alignment
 artifact X.  Design the data format to allow for separate columns
 whose meanings are for 'taxon id in first data set' and 'taxon id in
 the second data set' whenever external taxa are referenced.

 1. Establish some way to designate ('identify') data sets, and
 install in each alignment artifact a mapping table that maps external
 taxon ids into taxon ids local to the data set.  That is: a row of
 the table would say "when I write local taxon id Z, I mean whatever
 local taxon id W means when interpreted as a taxon id in external
 data set D" - that would be three columns.  Then, put the
 articulations in a separate table.
 This option has the
 advantage of being able to work with any number of data sets at the
 same time.  It is peculiar in that this Z - W - D table is itself a
 rudimentary alignment, making one wonder why we need two different
 kinds of alignment table.  Thus...

 1. For each column containing taxon ID values, allow values
 recognizable as 'qualified' taxon ids D.W for non-local taxa (W
 according to D).  (But taxon ids are unconstrained so an 'extension'
 D.W could easily collide with a native taxon id 'D.W', regardless of
 the choice of syntax.)

 1. For each column containing taxon ID values, allow connection to a
 second column containing data source ids D (awkward since there are
 multiple column types that all might contain taxon id values)

And so on.

The third option bears structural similarity to the "taxon name usage"
idea being kicked around in the TNC IG, except that it works at the
level of taxon ids instead of names.

I'm not sure how to evaluate these options so that they can be
compared somewhat objectively.  At least one should go hunting for
some kind of precedent.

## Source designators

It is certainly helpful if when looking at an alignment we have some
information about the sources that is more useful than "taxonomy 1".  But we don't want to replicate all that information
(maybe author, title, year, URL) on every mention of a source - if it is a bibliographic reference, for example, the text could be long and difficult to compare.
This implies that we need a table mapping local source labels (which could just be letters A, B or numbers 1, 2)
to the block of information that we have about the source and that, ideally, allows someone to track it down.

I think the TNC IG is working on this problem but it requires some review.  As a stopgap one can do what many people do anyhow, which
is to just make a table with a column for local id and a column for free text describing the source (essentially what the Euler/X format does).

Of course this commits us to having multiple data tables in our alignment artifact; thus the call for DwCA and tooling for it.  This may be awkward for some programmers to understand and implement - but then so would be any other solution.

## Representing disjointness

A typical structure in a taxonomy is an internal node N with child nodes N1, N2, ... Nk
It usually goes without saying that we are to interpret nodes N1, N2, ... Nk as 
mutually disjoint taxa that are all properly contained in the taxon we 
interpret N to be.  If you believe my discussion of ranks above, we would 
cement these relationships by giving N1, N2, ... Nk all the same rank.

This pattern is not difficult to represent in RCC-5, but any representation will suffer from either of two problems: either

 - a number of articulations that is quadratic in k, expressing all k(k-1)/2 disjointness relationships between the children, or
 - the introduction of arbitrary nodes to create a tree spanning N1, N2, ... Nk, with disjointness between the new nodes as a hack to reduce the number of articulations from quadratic to linear

These are both unpleasant.  DwC of course uses 'rank' to express mutual disjointness (we hope).  In the absence of ranks (e.g. in Newick format) we can assume that all children of a node N are disjoint.  The Euler/X format has an explicit way to write out mutually disjoint sets, quite separate from its general articulation syntax.  So we have in practice a number of ways to express mutually disjoint sets of more than two taxa without quadratic blowup.

In general terms I think we need to talk about 'mutually disjoint sets' that are notationally characterized.  They might be unnamed (as in Euler/X), named globally (as in ranks), or named locally (I don't know of any system that does this but it makes sense to me).

I'm not recommending anything in particular here, just noting that any complete solution has to address this question somehow.  I do not see this in any of the TNC IG discussions, where the participants are probably assuming, without explicit recognition, that DwC takes care of this issue (which it does in practice, but does not according to specification).
