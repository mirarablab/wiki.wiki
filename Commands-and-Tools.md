# Bash command-line utilities

There are plenty of bash commands that we use to summarize results and do many other things. These are handy tools. The main useful commands that you might want to look and become comfortable with are listed below. For good Linux tutorials look [here](http://ryanstutorials.net/linuxtutorial/) and [here](http://www.grymoire.com/Unix/). 

#### Sed
[sed](http://www.grymoire.com/Unix/Sed.html) (stream editor) is a Unix utility that parses and transforms text, using a simple, compact programming language. Here is a tutorial for [Sed](http://www.grymoire.com/Unix/Sed.html).

#### Grep
grep is a command-line utility for searching plain-text data sets for lines matching a regular expression. For more information look [here](http://www.grymoire.com/Unix/Grep.html), and [here](https://www.digitalocean.com/community/tutorials/using-grep-regular-expressions-to-search-for-text-patterns-in-linux).

We use grep and sed to generate csv files. Lets say that you have files with name `compare_trees.txt` under subfolders, which contains numbers between 0 and 1 as the results of your experiments. You would list all of them with their folder name with the command 

~~~bash
grep "[0-9]" */compare_trees.txt > results.csv
~~~ 

After that you might want to use ``sed`` to remove and clean your csv file. 
 
#### Awk
Awk is a programming language designed for text processing and typically used as a data extraction and reporting tool. For good tutorial look [here](http://www.grymoire.com/Unix/Awk.html).

#### Xargs
``xargs`` is used to remove or do some operation on long list of file names which were produced by ``find`` or ``grep`` commands. Xargs also can run commands on parallel, which makes it more convenient than `for loops`. A simple handout is available [here](http://www.unixmantra.com/2013/12/xargs-all-in-one-tutorial-guide.html).

#### Parallel
GNU ``parallel`` s a shell tool for executing jobs in parallel using one or more computers. A job can be a single command or a small script that has to be run for each of the lines in the input. The typical input is a list of files, a list of hosts, a list of users, a list of URLs, or a list of tables. A job can also be a command that reads from a pipe. GNU ``parallel`` can then split the input and pipe it into commands in parallel. A tutorial for using GNU ``parallel`` is available [here](https://www.gnu.org/software/parallel/parallel_tutorial.html).

For example, to run a script called ``myscript`` on all files with the file extension ``.tre`` with 5 jobs in parallel at a time, you can do the following:

```bash
parallel --jobs 5 ./myscript {} ::: *.tre
```

To direct standard output to a file or pipe, the ``>`` or ``|`` characters have to be wrapped in quotation marks, i.e., ``">"`` and ``"|"``. For example, you can do the following to gzip the output of ``myscript`` on the fly:

```bash
parallel --jobs 5 ./my_script "|" gzip ">" {}.out.gz ::: *.tre
```

You can also nest loops to obtain the Cartesian product. Below is an example:

```bash
parallel --jobs 1 echo "{1} shark, doo doo doo doo doo doo \({2}\)" ::: Baby Mommy Daddy Grandma Grandpa ::: $(seq 1 3)
```

This will output the following:

```
Baby shark, doo doo doo doo doo doo (1)
Baby shark, doo doo doo doo doo doo (2)
Baby shark, doo doo doo doo doo doo (3)
Mommy shark, doo doo doo doo doo doo (1)
Mommy shark, doo doo doo doo doo doo (2)
Mommy shark, doo doo doo doo doo doo (3)
Daddy shark, doo doo doo doo doo doo (1)
Daddy shark, doo doo doo doo doo doo (2)
Daddy shark, doo doo doo doo doo doo (3)
Grandma shark, doo doo doo doo doo doo (1)
Grandma shark, doo doo doo doo doo doo (2)
Grandma shark, doo doo doo doo doo doo (3)
Grandpa shark, doo doo doo doo doo doo (1)
Grandpa shark, doo doo doo doo doo doo (2)
Grandpa shark, doo doo doo doo doo doo (3)
```

#### Screen

* Some useful Bash commands. Screen is a terminal multiplexer. 

+ To multiplex several virtual consoles.

+ Access multiple separate login sessions inside a single terminal window

* You would detach and reattach from and to a screen terminal.

* Screen is often used when a network connection to the terminal is unreliable

+ A dropped network connection typically terminates all programs the user was running (child processes of the login session), due to the session ending and sending a "hangup" signal (SIGHUP) to all the child processes.

+ We only get detached from the terminal– so applications don't even know the terminal has detached, and allows the user to reattach the session later and continue working from where they left off.

+ Some useful Bash commands•We only get detached from the terminal– so applications don't even know the terminal has detached, and allows the user to reattach the session later and continue working from where they left off.•To make screen look like actual terminal(look at thislink), add the following line in your .bashrc/.bash_profile

~~~bash
export TERM=xterm
~~~

#### Pushd/popd
pushd and popd are commands used to work with the command line directory stack
#### Head/Tail
To see the first (last) 10 (or any given number) lines of the files we use ``head`` (``tail``) commands in Linux. 
####  While, For loop, If statements, test
#### tar/untar
To compress and archive many files and folders we use tar. Here is a tutorial for [tar](https://www.ccn.ucla.edu/wiki/index.php/Tar_Tutorial). Note that with tar you would append to an existing archive, or remove uncompressed files after adding them to archive file automatically. There is an option that you could make an archive that are available on a list, or list the files available in an archive. 
Also, you would use wildcards to extract only specific files from the archive. For more information look [here](https://www.cyberciti.biz/faq/linux-unix-extracting-specific-files/).

#### find
To find some files we use the command ``find``. For more examples look [here](https://www.tecmint.com/35-practical-examples-of-linux-find-command/), and [here](http://www.thegeekstuff.com/2009/03/15-practical-linux-find-command-examples/). Basically, with ``find`` you would search for folders, files, in a particular path. Also, in your searches you would specify maximum depth or minimum depth for your search.  

#### basename/dirname
These two names gives you the dirname, or the basename of the files. 

#### hostname
Gives you the hostname. For example if you are in TSCC, it might return ``tscc-login1.sdsc.edu``, and if you are on Comet it might return ``comet-ln3.sdsc.edu``. 
#### printf
You would use printf to format strings, numbers, and generally texts. [Here](http://wiki.bash-hackers.org/commands/builtin/printf) is a tutorial for printf. 
#### Bash basics, such as:
* \`command\`
* $(command)
* Pipe (|)
* cat/less/echo
* ln
#### paste
#### join
#### cut
Lets you cut out specific columns of a stream (either standard input or a file), where you can specify the delimiter using `-d` and you can specify the fields (columns) you want to extract using `-f`. Note that the columns use 1-based indexing, not 0-based indexing (e.g. the first column is column 1, not column 0).

For example, say I have a file named `test.txt` containing the following:
```
NIEMA:1:MOSHIRI:1
NIEMA:2:MOSHIRI:4
NIEMA:3:MOSHIRI:9
```
If I want to extract the 2nd and 4th columns, I can do the following:

```bash
cat test.txt | cut -d':' -f2,4
```

which will output the following:

```
1:1
2:4
3:9
```

It is also useful to pipe the output of `cut` into `cut` again if there are different delimiters in your data. For example, say I have a file `test.txt` containing the following:

```
NAME:NIEMA MOSHIRI
NAME:ERFAN SAYYARI
```

If I want to cut out the first names only, I can do the following:

```bash
cat test.txt | cut -d':' -f2 | cut -d' ' -f1
```

which will output the following:

```
NIEMA
ERFAN
```

#### tr
Copies the standard input to the standard output with substitution or deletion (using `-d`) of selected characters. Say I have a file `test.txt` containing the following:

```
Niema Moshiri
Erfan Sayyari
```

If I want to replace all spaces with commas, I can do the following:

```bash
cat test.txt | tr ' ' ','
```

which will output the following:

```
Niema,Moshiri
Erfan,Sayyari
```

If I want to delete all instances of the character `a`, I can instead do the following:

```bash
cat test.txt | tr -d 'a'
```

which will output the following:

```
Niem Moshiri
Erfn Syyri
```

#### chmod
#### scp, and ssh

#### generating large random numbers: 
~~~bash
rand=$(perl -e 'print int(rand(2**32-1))'); 
~~~

#### Regular expressions

Regular Expressions: a regular expression is a sequence of characters that define a search pattern, mainly for use in string matching, i.e. "find and replace"-like operations. For good tutorial look [here](http://www.grymoire.com/Unix/Regular.html), and [here](http://ryanstutorials.net/regular-expressions-tutorial/#learning). 

# Dendropy python package
 
# Generating Trees
## Simphy

# Generating sequences

# Indelible

# Alignment tools

## Pasta
## Sepp
## UPP

# Tree inference tools

## RAxML
## FastTree
## IQ-Tree
## ASTRAL
## ASTRID
## NJsT


# Tree visualization tools

## DiscoVista
## Ape
## FigTree


# Useful repositories

## Newick Utility

The newick utility is another set of useful commands that we frequently use for many purposes like rerooting, displaying, getting leafsets, computing branch lengths, editing trees, contracting low branches, collapsing trees into clades, et. You would download the latest version [here](http://cegg.unige.ch/newick_utils).

They provided examples and tutorial that you would use.

### Examples
Here we provide a set of applications of newick utility:

#### Derooting

~~~bash
nw_reroot -d treefile
~~~

#### Rerooting

~~~bash
nw_reroot treefile taxon
~~~

#### Contracting low support branches


Let's say that you want to contract the branches with bootstrap support below or equal to a threshold (e.g. 5%). In this case you would use this:
 
~~~bash
nw_ed treefile 'i & (b<=5)' o;
~~~


#### Displaying the tree

~~~bash
nw_display treefile
~~~

#### Information regarding the tree 

To see number of edges, and polytomies in a tree you would use the command

~~~bash
nw_stats treefile
~~~

If you want information to be written in horizontal format use this instead

~~~bash
nw_stats -fl treefile
~~~

#### Getting the topology

~~~bash
nw_topology treefile
~~~

#### Getting leaf labels
~~~bash
nw_labels -I treefile
~~~

#### Drawing bootstrap supports

In order to draw bootstrap supports on a references trees, having bootstrapped trees using newick utilities, you need to first reroot both bootstrapped trees and reference tree from the same place. Then you need to use nw_support.

~~~bash
nw_reroot referencetree taxon > referencetree.rerooted
nw_reroot bootstraptrees taxon > bootstraptrees.rerooted
nw_support referencetree.rerooted bootstraptrees.rerooted > referencetree.rerooted.final
~~~



## Global repository
 
The GitHub repository [global](https://github.com/smirarab/global).

*Has many handy tools that we use for many purposes like comparing trees, and computing RF distances between estimated and true gene trees and species trees, summarizing bootstrap information of the trees, converting fasta alignments to phylip, and many other useful commands. 

## Some useful tools and scripts 

A collection of command-line tools that Niema wrote to make various repetitive tasks more convenient. These tools available [here](https://github.com/niemasd/tools).

The tool called `numlist` is very useful for a quick summarization of numerical data. 

## Bootstrapping repository 

This repository is generated by [Erfan Sayyari](https://github.com/esayyari), and contains a bunch of useful bash and python scripts to generate sequences on gene trees, estimating gene trees, and doing bootstrapping automatically. This repository is available here: [bootstrapping]( https://github.com/esayyari/bootstrap).

# R and Rstudio

R is a free software environment for statistical computing and graphics. You could run R on UNIX platforms, Windows and MacOS. You would download R from [here](https://cran.r-project.org/mirrors.html). 

[RStudio](https://www.rstudio.com) is a free and open-source integrated development environment (IDE) for R. You would download it from [here](https://www.rstudio.com/products/rstudio/download/).

A nice tutorial for the R is available at [this link](http://www.r-tutor.com/r-introduction). 

The most frequent data structure that we use in R is [data frame](http://www.r-tutor.com/r-introduction/data-frame), which is used for storing data tables.

### reading the csv files

Please install R for your own use on your machine. Rstudio is a really good editor. 
Reading a csv file where the separator is space instead of comma. 
In this file we don't have any header for the columns, and R automatically assigns names to columns with the format V1, V2, etc. 

~~~r
d <-read.csv("file.csv",sep=" ",header=F)
~~~

If the file has headers use it in this way
~~~r
d<-read.csv("file.csv",sep=" ",header=T)
~~~

## ggplot2
ggplot2 figures are generally nicer than most of the other tool figures. Main command that we use for generating figures are either `ggplot()` or `qplot()`. Then we add more options to them. Here is a good tutorial for [ggplot2](http://tutorials.iq.harvard.edu/R/Rgraphics/Rgraphics.html). In ggplot2 we use Aesthetic Mapping and means  "something you can see". Examples include: 

* position (i.e., on the x and y axes)
* color ("outside" color)
* fill ("inside" color)
* shape (of points)
* linetype
* size

Then we add geometry and other options to these. The geometries that we mostly use are:

* [stat_summary](http://ggplot2.tidyverse.org/reference/stat_summary.html)
* [geom_point](http://ggplot2.tidyverse.org/reference/geom_point.html)
* [geom_line](http://ggplot2.tidyverse.org/reference/geom_path.html)
* [geom_boxplot](http://ggplot2.tidyverse.org/reference/geom_boxplot.html)
* [geom_density](http://ggplot2.tidyverse.org/reference/geom_density.html)
* [geom_bar](http://ggplot2.tidyverse.org/reference/geom_bar.html)
* [geom_violin](http://ggplot2.tidyverse.org/reference/geom_violin.html)

Then we add other options and settings using these:
* [theme](http://ggplot2.tidyverse.org/reference/theme.html)
* [other ggthemes](http://ggplot2.tidyverse.org/reference/ggtheme.html)

For coloring we use these
* [colorbrewer](http://colorbrewer2.org)
* [scale_brewer](http://ggplot2.tidyverse.org/reference/scale_brewer.html)
* [scale_linetype](http://ggplot2.tidyverse.org/reference/scale_linetype.html)
* [scale_shape](http://ggplot2.tidyverse.org/reference/scale_shape.html)

You would find examples at the given links or at this [tutorial](http://tutorials.iq.harvard.edu/R/Rgraphics/Rgraphics.html).

## reshape2 and reshape
Two important functions inside the reshape2 package are `dcast` and `melt`, which are used to transform data between wide and tall format, and summarizing it based on some columns and values. You might find this [tutorial](http://seananderson.ca/2013/10/19/reshape.html) useful. 

## reordering levels of data frame

Sometimes we need to represent levels of a data frame in a specific order. To do this we use this command:
~~~r
d$V1 <- factor(d$V1, levels = newlevels)
~~~

Here is an example:
~~~r
df <- data.frame(f = 1:4, g = letters[1:4])
df
#   f g
# 1 1 a
# 2 2 b
# 3 3 c
# 4 4 d

levels(df$g)
# [1] "a" "b" "c" "d"

df$g <- factor(df$g, levels = letters[4:1])
# levels(df$g)
# [1] "d" "c" "b" "a"

df
#   f g
# 1 1 a
# 2 2 b
# 3 3 c
# 4 4 d
~~~

## Other important packages 
You might find [``plyr``](http://seananderson.ca/2013/12/01/plyr.html), ``scales`` packages useful. Also, you might find these functions inside R useful as well. For latex package you might want to use [``Hmisc``](https://www.rdocumentation.org/packages/Hmisc/versions/4.0-3)

* quantile
* summary
* [Generating random numbers](http://www.cookbook-r.com/Numbers/Generating_random_numbers/)
+ [rnorm](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Normal.html), [runif](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Uniform.html), [rlnorm](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Lognormal.html), [rgamma](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/GammaDist.html), [rbinom](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Binomial.html), [rmultinom](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Multinom.html), [rexp](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Exponential.html), [rgeom](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Geometric.html), and [rbeta](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Beta.html). For log-uniform distribution you need another package [KScorrect](https://rdrr.io/cran/KScorrect/). The function for log-uniform in this package is [rlunif](https://rdrr.io/cran/KScorrect/man/dlunif.html).

# Tools for writing papers
## LaTex
For generating manuscripts we use LaTex, which is a document preparation system for high-quality typesetting. For more information, you would take a look at [here](https://www.latex-project.org/about/). Here is a good tutorial for [LaTex](https://www.overleaf.com/latex/learn/free-online-introduction-to-latex-part-1)

### Overleaf 
[Overleaf](https://www.overleaf.com) is an online LaTeX and Rich Text collaborative writing and publishing tool, where multiple users can edit and work on a manuscript at the same time. We use Overleaf to write the papers.

## Mendeley
[Mendeley](https://www.mendeley.com/) is a combination of a desktop application and a website, which we use manage, share and discover both content and contacts in research. You would download it [here](https://www.mendeley.com/downloads). 

Mendeley has a [web importer](https://www.mendeley.com/reference-management/web-importer) which could be used to import and add papers to the desktop software.

Finally, you would link your Mendeley with Overleaf so they automatically get synced and your new papers, get added to the manuscript. You would find more information [here](https://www.overleaf.com/blog/184-mendeley-integration-is-here-import-your-mendeley-reference-library-into-overleaf).
 
## InkScape
[Inkscape](https://inkscape.org/en/) is a professional quality vector graphics software that we sometimes use to generate more meaningful figures for the papers. Inkscape runs on Linux, Mac OS X and Windows. 