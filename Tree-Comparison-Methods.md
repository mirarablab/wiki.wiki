## TreeCMP

TreeCMP Can compute the following metrics:

- MS
- ?

#### Link:
- Link to tool: [github](https://github.com/TreeCmp)
#### Installation:
#### Input/Output:
#### Tricks/point:

## compareTrees.* (for FN, FP, RF) 

Is a fast tool for computing 

- FN
- FP
- Thus, RF
- Number of branches in a tree
- Comparing per-branch annotation and length for branches shared between two trees

#### Link:
#### Installation:
#### Input/Output:
#### Tricks/point:

## quartet/triplet distances
#### Link:
#### Installation:
#### Input/Output:
#### Tricks/point:

## Compatibility

Compatibility is one of the most powerful ways to compare trees. Two branches are compatible if they can be both parts of the same tree. When you have trees with polytomies (e.g., contracting low support branches), compatibility is the best metric to use. Compatibility also handles a lack of resolution gracefully. 

#### Link:
As part of my [global](https://github.com/mirarablab/global) repostirory, I have the following 
* [bash script](https://github.com/mirarablab/global/blob/master/src/shell/compareTrees.compatibility)

#### Installation:

* If you have installed [global](https://github.com/mirarablab/global), you are good to go. Just run `compareTrees.compatibility`. 
    * You want to make sure you have java. 
* If you do not have [global](https://github.com/mirarablab/global), you have two options. 
    1. Install [global](https://github.com/mirarablab/global)
    2. Manual installation of just this script:
       * Download https://github.com/mirarablab/global/blob/master/lib/phylonet_v2_5_compat.jar
       * Download [bash script](https://github.com/mirarablab/global/blob/master/src/shell/compareTrees.compatibility) and updated it to point to the jar file downloaded above. 

#### Input/Output:
**Input:** two newick tree files

* Reference tree file: a file with a single newick tree in it
* Estimated tree file: a file with one or ore newick trees in it (one per line)

**Output:**
* Standard out: one line per tree in the estimated tree file, giving the number of branches in the reference tree that are incompatible with the estimated tree and the number of branches in the estimated tree that are incompatible with the reference tree 
* Standard error: 
    * An annotated tree that for each branch of the reference tree tells you how many of the estimated trees were incompatible with it

#### Tricks/point:

* Note that the number of branches that are incompatible is not a symmetric number. 
* Internal node labels are problematic (if repeated). You may need to remove internal node labels (e.g., bootstrap support). Consider using `nw_topology -I` to do that. 
* I think this code phylonet dislikes funky characters in taxon names; this includes quotation.