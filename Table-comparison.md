
The problem I'm describing here is part of a larger problem I'm trying
to solve, which has to do with matching hierarchies.  But to match
hierarchies, you have to match the tips of the trees, and the
following is how I understand that subproblem.

I'm looking mainly for conceptual help e.g. how to employ the idea of entropy or information content.

Define table to be a pair <P, R> where:

 1. P is a smallish finite set of 'properties',

 2. rows is a largish finite set of 'partial tuples' of values keyed by the
    table's properties (i.e. each row in a table is a partial
    function from the table's properties to values),

 3. values come from some countable domain such as strings.

A property-keyed component of a row, or the projection of a row onto a
property, is called a 'cell' of that row.  A 'column' of a table is
the cells in the table under one of the properties (keyed by row).

The goal is to align or compare or 'diff' two tables <P,R> and <P',R'>, allowing 
for modest differences between data values in matched rows.  An alignment is a bijection between a subset of R and a subset of R' that is as large as possible while (intuitively speaking) minimizing some kind of discord measure.

We'll try to align the tables based on shared property values, so WLOG
we can assume that P = P'.

Obviously if there is a primary key (perhaps multi-column) that is
reliable for determining row identity and present for every record in
both tables, the problem is solved.  This is the normal case for a
database join, say.  But here, there are errors, redundancy, and
missing data, no knowledge of what the primary key would be if
there were one, and so on.

All the applications I have in mind - delta computation, merge,
consensus - have to start with some kind of alignment between the rows
of the two tables.  Alignment should be based on a 'similarity' or 'distance' measure between rows.
I see a few problems here.

1. Doing _all_ pairwise comparisons, of each row in R to each row in R', is
not computationally feasible.  Some of these tables have millions
of rows.  (However, joining the two tables by indexing based on keys
computed from the rows _is_ feasible.)

2. I don't see how best to edit distance.  You could count the number of fields that both rows possess that disagree, but
some properties are more informative than others - less missing data,
more distinct values, better correlation with other columns, and so on.

3. Deciding whether an edit distance is small enough to warrant a
determination of row equivalence, a determination of row
inequivalence, or a determination of equivocation (warning that a
confident answer can't be given), has not obvious answer.  If there
are thresholds then it's not clear how to set them, although the input
tables should be able to provide some guidance - e.g. might be able to
assume that no row should be equivalent to another within the same
table (or that if they can, some meta-indication of row 'synonymy' is
encoded in the input).

Here's what I have so far for a possible method:

Define a 'predicate' to be a (property, value) pair.

(Without at least one predicate shared between a pair of rows from the
two tables, we have no basis for matching them.  Yes we could put an
edit distance on values, and look for similar but unequal values, but
I want to keep this simple for now.)

Make a list of all predicates that occur in both tables, and sort it by some
entropy-inspired metric (TBD).  Predicates that are repeated fewer times
within tables are better (more informative).  Predicates that are overused can be discarded.  (Set a
threshold at, say, maximum 5 rows using a predicate in each table - of
course we all hate thresholds)

Now go through the predicates looking for records to match, until either the
potential matches start getting awful or we run out of records, and
then give up.  If the threshold (above) is 5 records, then we have at
most 25 record pairs to compute distance for.  Sort pairs by distance,
look for clear exclusive winners, and pick those as matches.

'Clear winner' again implies some kind of thresholding, as does clear
mismatch; and it would be useful (for further curation) to provide a
report in cases where there is equivocation.

With the particular tables I'm looking at, what I'm describing is just
an abstraction of methods already in use
([e.g.](https://doi.org/10.3897/BDJ.5.e12581)). These methods run in
near-linear time on tables with a few million records, for the inputs they're used with.

I may have not said enough here about the nature of the data and prior information about how columns are used, but I wanted to see how far I could get with this.

A key issue here is missing data (it's impossible to use one-sided data in
comparisons).

My questions are: 

1. Has this problem already been solved?

1. How to quantify predicate and property importance (for the proposed sort step)?

1. What should the distance metric be?  I think it's somehow based on
   the information content (or entropy) of columns - but I'm not sure how
   to quantify that in a principled way.

2. How to compute thresholds?  I can do it by trial and error, and I
   may have to since it's possible the answer is application dependent.

3. Is there any training data?  I'd prefer to do this without since the shape of the inputs (number of rows, number of columns, meanings of the columns, curation quality) is so different from one instance of the problem to the next.  However I can produce priors if that turns out to be necessary.

This problem makes me think of Crosscat
(http://probcomp.csail.mit.edu/software/crosscat/).  I don't think
this is a problem that requires heavy-duty statistical inference, (a) using 'industrial' methods on small data sets would be interesting, and (b) to
estimate certain parameters, it might be helpful to take some small
samples.

-----

Timothy Danford suggests looking at the [record matching literature](https://en.wikipedia.org/wiki/Record_linkage).

Cameron Freer suggests the following reading:

 * John Malmaud.  [Extracting Entities and Relations from Web Tables Using a
Non-parametric Generative Model](https://www.cs.ubc.ca/~murphyk/Papers/baylearn.pdf).
 * Tamara Broderick. [Variational Bayes for Merging Noisy Databases](https://arxiv.org/abs/1410.4792).