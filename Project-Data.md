## Overview

A brief overview of the biological functions and properties of the DENV genome features [defined in Dengue-GLUE](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/glue/dengueFeatures.glue):

1.  **5' UTR (5' Untranslated Region)**: This region is crucial for the initiation of translation and plays a role in the stability and regulation of the viral RNA. It often contains elements that interact with host translation machinery.

2.  **Precursor Polyprotein**: The Dengue virus genome is translated into a single polyprotein, which is subsequently cleaved into individual proteins. This polyprotein is essential for producing both structural and non-structural proteins required for viral assembly and replication.

3.  **Structural Proteins**: These proteins, including the capsid, premembrane, membrane, and envelope proteins, make up the virus's protective shell. They facilitate viral entry into host cells and play roles in immune evasion.

    -   **Capsid Protein C**: Encapsulates the viral RNA, protecting it and aiding in the delivery of the genome into host cells.
    -   **Envelope Protein**: Interacts with host cell receptors, enabling the virus to enter host cells.
    -   **Premembrane Protein (prM)**: Protects the envelope protein during virus assembly and is involved in the maturation process.

4.  **Non-structural Proteins**: These proteins, such as NS1, NS3, and NS5, are involved in viral replication and pathogenesis. They have roles in RNA replication, immune evasion, and manipulating host cell processes.

    -   **NS1**: Involved in viral replication and is a target for the immune response; it also helps in the pathogenesis of dengue.
    -   **NS3**: Functions as a protease and helicase, crucial for processing the polyprotein and replicating the viral RNA.
    -   **NS5**: The RNA-dependent RNA polymerase responsible for replicating the viral genome.

5.  **3' UTR (3' Untranslated Region)**: Similar to the 5' UTR, the 3' UTR plays a significant role in RNA stability, translation efficiency, and the regulation of viral replication. It often contains elements that interact with host factors to enhance viral propagation.

* * * * *

## Sequence Data

Sequences contained within the project repository.

The 'sources' directory contains the following sequence sets:

* **ncbi-master-refseqs**: The 'master' references for each DENV serotype, in GenBank XML format

* **fasta-refseqs-yale-denv1**: Reference sequences for DENV1 lineages, in FASTA format.
* **fasta-refseqs-yale-denv2**: Reference sequences for DENV2 lineages, in FASTA format.
* **fasta-refseqs-yale-denv3**: Reference sequences for DENV3 lineages, in FASTA format.
* **fasta-refseqs-yale-denv4**: Reference sequences for DENV4 lineages, in FASTA format.

* **fasta-testseqs-denv1**: Test sequences for DENV1 lineages, in FASTA format.
* **fasta-testseqs-denv2**: Test sequences for DENV2 lineages, in FASTA format.
* **fasta-testseqs-denv3**: Test sequences for DENV3 lineages, in FASTA format.
* **fasta-testseqs-denv4**: Test sequences for DENV4 lineages, in FASTA format.

* * * * *

## Alignment Tree

Dengue-GLUE makes use of GLUE's [Alignment Tree](https://github.com/giffordlabcvr/gluetools/wiki/Alignments-and-Alignment-Trees) data structure.

The alignment tree declaration statements for the project build are **[here](https://github.com/giffordlabcvr/Dengue-GLUE/tree/main/glue/alignmentTree)**.

To see the alignment hierarchy and constraining references:

```
GLUE> project dengue list alignment 
+====================+==================+===============================+
|        name        |   parent.name    |       refSequence.name        |
+====================+==================+===============================+
| AL_DENV_1          | -                | REF_MASTER_DENV1              |
| AL_DENV_1I         | AL_DENV_1        | REF_DENV_1I_KU509258          |
| AL_DENV_1II        | AL_DENV_1        | REF_DENV_1II_JQ922547         |
| AL_DENV_1III       | AL_DENV_1        | REF_DENV_1III_EU179860        |
| AL_DENV_1III_A     | AL_DENV_1III     | REF_DENV_1III_A_EU179860      |
```

(Only the first few lines of the result are shown).

* * * * * 

## Phylogenetic Trees

Phylogenetic trees of DENV reference sequences were constructed by running **[this](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/glue/dengueComputeRefPhylogenies.glue)** GLUE command file.

Separate phylogenetic trees of reference sequences were constructed for each DENV serotype.

### Phylogeny PDFs

* Denv 1 lineages **[(pdf)](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/trees/denv1ReferencePhylogenyYaleMidpointRerooted.tree.pdf)**
* Denv 2 lineages **[(pdf)](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/trees/denv2ReferencePhylogenyYaleMidpointRerooted.tree.pdf)**
* Denv 3 lineages **[(pdf)](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/trees/denv3ReferencePhylogenyYaleMidpointRerooted.tree.pdf)**
* Denv 4 lineages **[(pdf)](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/trees/denv4ReferencePhylogenyYaleMidpointRerooted.tree.pdf)**

* * * * * 
