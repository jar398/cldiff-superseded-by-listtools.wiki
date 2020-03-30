Welcome to the cldiff wiki!

* Documentation of method
* Try out more taxonomic sources e.g. CoL, MSW 2/3/4
* Translation to RCC-5
* Method
    * Handle 'unclassified' ('incertae sedis') containers and child rank inconsistencies
    * Compute RCC-5 `>` vs. the usual `=` when B-taxon has no exact A-taxon MRCA match
    * Eliminate NCBI 'containers' without losing implicit disjointness claims (e.g. via ranks or via 'mutexes')
    * Quantified uncertainty (confidence in RCC-5 judgments)...
* Display
    * Fix display of synonyms; maybe 3 columns: accepted A-taxon, synonym (or accepted) enabling match to B, accepted B-taxon
    * Stop eliding repeated names; maybe put name comparison (`=`) in a separate column
    * Show B nesting level somehow?  Show A nesting better (indentation??)?  Deal with ranks better?  (NCBI ranks are not always consistent, sometimes not given at all)
    * Group A-taxon children according to their B-taxon parent, when an A-group is split into multiple B-groups
    * Maybe show all consistent RCC-5 options, as opposed to just suggesting one?  Hmm...
* Questions
    * Is there a sensible way to distinguish 'wholly new' from, say, splitting?  Or to suggest to the user that either is a possibility for 'no match'?  (in the case of Genbank, we could look at the sequence records maybe, as a heuristic??)