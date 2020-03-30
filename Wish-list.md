Welcome to the cldiff wiki!

* Documentation of method
* Try out more taxonomic sources e.g. CoL, MSW 2/3/4
* Translation to RCC-5
* Method
    * Fix display of synonyms; maybe 3 columns: accepted A-taxon, synonym (or accepted) enabling match to B, accepted B-taxon
    * Compute RCC-5 `>` vs. the usual `=` when B-taxon has no exact A-taxon MRCA match
    * Eliminate NCBI 'containers' without losing implicit disjointness claims (e.g. via ranks or via 'mutexes')
    * Quantified uncertainty (confidence in RCC-5 judgments)...
* Display
    * Stop eliding repeated names; maybe put name comparison (`=`) in a separate column
    * Show B nesting level somehow?  Show A nesting better?  Deal with ranks better?  (NCBI ranks are not always consistent, sometimes not given at all)
    * Group A-taxon children according to their B-taxon parent, when an A-group is split into multiple B-groups
