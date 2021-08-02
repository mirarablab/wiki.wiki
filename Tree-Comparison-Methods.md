## TreeCMP

TreeCMP Can compute the following metrics:

- MS
- ?

#### Link:
- Link to tool: [github](https://github.com/TreeCmp)
#### Installation:
#### Input/Output:
#### Tricks/point:

## compareTrees.missingBranch (for FN, FP, RF) 

Is a fast tool for computing 

- FN
- FP
- Thus, RF

#### Link: 

[https://github.com/balabanmetin/compareTrees.git](https://github.com/balabanmetin/compareTrees.git)

(Adapted from http://www.microbesonline.org/fasttree/treecmp.html)

#### Installation: 
Clone the repository and ready to run.

`git clone https://github.com/balabanmetin/compareTrees.git`


#### Input/Output: 
The tool takes two Newick trees as input:

`compareTrees.missingBranch reference.nwk inferred.nwk`

which reports a single space-delimited row with the following fields.

| number of bipartitions | number of false negative (FN) bipartitions | the proportion of false negative bipartitions |
|------------------------|---------------------------------------|-----------------------------------------------|


If reference and inferred trees do not have an identical set of leaves, run :

`compareTrees.missingBranch reference.nwk inferred.nwk -simplify`

which simplifies both trees to the intersection of leaves set before computing FN.

When run with `-simplify` option, FN, and FP is equal. Therefore, in this case, FN is equal to RF/2.

#### Tricks/point:

if internal nodes have labels, the command above might fail. The simplest solution is:

`compareTrees.missingBranch <(nw_topology -bI reference.nwk) <(nw_topology -bI inferred.nwk) -simplify`

where `nw_topology` is a command in newick utilites.

## tqDist: computing quartet/triplet distances
#### Link: [tqDist](https://users-cs.au.dk/cstorm/software/tqdist/)
#### Installation:

First, download the latest version of the tqDist (C++ source file).
Next, unpack the source code and execute the following commands in a terminal (assuming you downloaded version 1.0.2):

```
    cd <path-to-file>
    tar -xvf tqDist-1.0.2.tar.gz
    cd tqDist-1.0.2/
```

Next, check if cmake is installed on your system: try typing `cmake` to see if it is installed.
If not, install cmake either by pip:

``` pip install cmake ```

or download and install from the [cmake official page](https://cmake.org).

After you are certain that cmake is installed. Continue building the tqDist software as follows:

```
    cmake .
    make
    make test
    make install
```
Now you should have the following executables available: `triplet_dist`, `quartet_dist`, `pairs_triplet_dist`, `pairs_quartet_dist`, `all_pairs_triplet_dist`, `all_pairs_quartet_dist`. Try typing each of these names in the terminal to see the help message.

#### Input/Output:

The two basic scripts are `triplet_dist` and `quartet_dist`. The other 4 scripts are just wrappers to handle more than one pair of input trees.

Usage: triplet_dist [-v] <filename1> <filename2>
Usage: quartet_dist [-v] <filename1> <filename2>

Where <filename1> and <filename2> point to two files each contains one tree in Newick format. In both trees all leaves must be labeled and the two trees must have the same set of leaf labels. The triplet/quartet distance between the two trees will be printed to stdout. To get more numbers, such as the resolved/unresolved matching triplets/quartets of the two trees, run the tool with -v. Read the help message for more details.

#### Tricks/point:

By default, the triplet score is the total matching triplets, both resolved and unresolved ones, in the two trees. The triplet distance is (n choose 3) substracting triplet score. Similar for quartet score.

If you run with -v option, there will be a "normalized" triplet/quartet distance reported. However, note that this number is normalized by the total number of triplets/quartets (i.e. n choose 3 or n choose 4), NOT the number of *resolved* triplets/quartets. Therefore, if you want to only count the *resolved* triplets/quartets and want to normalize this number, you will need to compute the number of resolved triplets/quartets in tree1 (or tree2). To do that, run the tool to compare tree 1 (or tree 2) to itself, then use this number to normalize the *resolved* matching triplet/quartet. This is the *true positive rate* (TPR) of the triplets/quartets in tree 2 to tree 1. Note that the TPR is assymmetric, depending on whether you use tree 1 or tree 2 to normalize. To get the distance, substract this number from 1. This is also the *fasle negative rate* (FNR).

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