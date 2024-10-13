## Overview

Dengue GLUE offers a range of tools for classifying DENV sequences. For sequences of known serotype, GLUE provides a robust **[lineage assignment protocol](https://github.com/giffordlabcvr/Dengue-GLUE/wiki/Genotyping-Tools)** based on maximum likelihood, called **maximum likelihood clade assignment (MLCA)**.

For DENV sequences that have not been assigned to a serotype (i.e., DENV1, DENV2, DENV3, or DENV4), a BLAST-based serotype recognition module, `dengueSerotypeRecogniser`, is provided.

## BLAST-Based Serotype Recognition in Dengue-GLUE

Dengue-GLUE provides functionality for rapidly assigning DENV sequences to serotypes via the `dengueSerotypeRecogniser` module.

The **`dengueSerotypeRecogniser`** module is a custom implementation of GLUE's **[blastSequenceRecogniser](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/blastSequenceRecogniser)** module. This module uses [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) and a set of category-associated reference sequences to assign sequences to categories. The config file for the `dengueSerotypeRecogniser` module can be found **[here](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/modules/assignment/dengueSerotypeRecogniser.xml)**.

To run the recogniser module, start by referencing the module by name and then providing the [module-specific command](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/blastSequenceRecogniser) you wish to execute, as shown here:

```
Mode path: /project/dengue
GLUE> module dengueSerotypeRecogniser recognise 
```

Remember you can use [tab completion](https://en.wikipedia.org/wiki/Command-line_completion) to see options for the next command element: for example, options for input to the `recognise` command will be shown when tab complete is used as shown below:

```
Mode path: /project/dengue
GLUE> module dengueSerotypeRecogniser recognise 
fasta-document    file              sequence
```

Below is an example of a complete command, in which the `dengueSerotypeRecogniser` module is used to perform recognition on a single specific sequence contained within the Dengue-GLUE project database. The sequence is referenced via a where clause and its unique `sequenceID` value:

```
GLUE> module dengueSerotypeRecogniser recognise sequence -w "sequenceID = 'FJ639811.1_2005'"

+======================================+============+===========+
|           querySequenceId            | categoryId | direction |
+======================================+============+===========+
| fasta-testseqs-denv1/FJ639811.1_2005 | 1          | FORWARD   |
+======================================+============+===========+
```

Results are shown in tabular text format. The `categoryId` field gives the serotype.

* * * * *