# BIOME9-canine-CE-cAD-microbiome
Data and analysis associated with the study investigating gut microbiome signatures in healthy dogs, dogs with chronic enteropathy, and dogs with canine atopic dermatitis.

# Full-Length 16S rRNA Sequencing Reveals Species-Level Gut Microbiome Alterations in UK Dogs with Chronic Enteropathies and Atopic Dermatitis

This repository contains the sample metadata and bacterial taxonomic abundance data associated with the research article:

**Abu-Helil B, Kamdi Y, Teketi I.** *Full-Length 16S rRNA Sequencing Reveals Species-Level Gut Microbiome Alterations in UK Dogs with Chronic Enteropathies and Atopic Dermatitis.*

**Affiliation:** BIOME9 Limited, AberInnovation, Aberystwyth Innovation and Enterprise Campus, Gogerddan Campus, Aberystwyth University, Ceredigion, SY23 3EE, UK.

Submitted to **Applied Microbiology (MDPI)**.

## Study Overview

This study investigated differences in the faecal bacterial microbiome of healthy UK dogs and dogs with chronic enteropathies (CE) or canine atopic dermatitis (cAD) using full-length 16S rRNA gene sequencing.

The final study population consisted of **279 unique canine faecal samples**:

* Healthy: n = 79
* Chronic enteropathy (CE): n = 65
* Canine atopic dermatitis (cAD): n = 135

This repository contains the complete sample metadata used for the analysis and the corresponding species-level bacterial abundance tables.

## Repository Contents

### Metadata

The metadata file contains the sample-level variables available for the dogs included in the study and represents the dataset used for the reported analyses.

All metadata variables have been retained to provide transparency regarding the data collected and available for analysis.

Variables include information relating to canine demographics, diet, clinical history and symptoms, medication and supplement use, lifestyle, environment, sample collection and processing, and study cohort classification.

Each microbiome sample is assigned a unique six-character identifier in the `Sample_ID` column. This identifier provides the primary link between the metadata and the corresponding bacterial abundance table.

The primary study classifications are provided in the `Manuscript_Group` and/or `Group` fields:

* `Healthy` — healthy reference cohort
* `CE` — chronic enteropathy
* `cAD` — canine atopic dermatitis

Missing or unavailable metadata values are represented by blank fields.

### Bacterial Abundance Tables

A separate bacterial taxonomic abundance table is provided for each microbiome sample.

Files follow the naming convention:

`SampleID_Batch.biome9.csv`

For example:

`1ENKCU_B27.biome9.csv`

where:

* `1ENKCU` is the unique sample identifier corresponding to `Sample_ID` in the metadata file.
* `B27` identifies the sequencing batch in which the sample was processed.

The sequencing batch suffix is not part of the biological sample identifier.

## Abundance Table Structure

Each abundance table contains bacterial taxa identified within an individual faecal sample following full-length 16S rRNA sequencing and taxonomic classification.

The columns are:

* `species` — species-level bacterial taxonomic assignment.
* `barcode01`–`barcode24` — the Oxford Nanopore Technologies (ONT) sequencing barcode assigned to the sample during multiplexed sequencing. The specific barcode column varies according to the barcode used for that sample.
* `total` — number of sequencing reads assigned to the corresponding bacterial taxon.
* `superkingdom` — superkingdom-level taxonomic assignment.
* `kingdom` — kingdom-level taxonomic assignment.
* `phylum` — phylum-level taxonomic assignment.
* `class` — class-level taxonomic assignment.
* `order` — order-level taxonomic assignment.
* `family` — family-level taxonomic assignment.
* `genus` — genus-level taxonomic assignment.
* `tax` — complete semicolon-delimited taxonomic lineage associated with the species-level assignment.

For example:

`Bacteria;Bacteria_none;Actinobacteria;Actinomycetia;Corynebacteriales;Corynebacteriaceae;Corynebacterium;Corynebacterium mustelae`

## Read Counts and Relative Abundance

The `total` column contains the **sequencing read count** assigned to each bacterial taxon within that sample.

The abundance tables contain read counts rather than pre-calculated relative abundance percentages.

Relative abundance can be calculated as:

**Relative abundance = taxon read count / total bacterial read count for the sample**

or, as a percentage:

**Relative abundance (%) = (taxon read count / total bacterial read count for the sample) × 100**

## Linking Metadata and Abundance Data

The unique six-character `Sample_ID` connects the metadata and microbiome abundance data.

For example:

`Sample_ID: 1ENKCU`

corresponds to:

`1ENKCU_B27.biome9.csv`

where `B27` records the sequencing batch associated with the sample.

Dog names recorded in the original analytical metadata, including the `Animal.Name` and `Dog.Name` variables, have been retained as part of the complete metadata dataset used for the study. The unique `Sample_ID` should be used as the primary identifier for linking files and conducting analyses.

## Data Anonymisation and Privacy

The deposited dataset has been anonymised with respect to **human participants and dog owners**.

No owner names, contact details, addresses, email addresses or other direct human identifiers are included.

Canine-level variables, including dog names, have been retained as part of the original research metadata and to provide transparency regarding the complete dataset used for analysis.

## Data Use

These data are provided to support transparency, reproducibility and further scientific investigation of the canine gut microbiome.

The complete metadata are provided to demonstrate the variables collected and available during the study. Users should refer to the associated publication for definitions of the study cohorts and detailed descriptions of sample collection, DNA extraction, full-length 16S rRNA sequencing, bioinformatic processing and statistical analyses.

## Citation

When using these data, please cite the associated publication:

**Abu-Helil B, Kamdi Y, Teketi I.** *Full-Length 16S rRNA Sequencing Reveals Species-Level Gut Microbiome Alterations in UK Dogs with Chronic Enteropathies and Atopic Dermatitis.*

Publication details and DOI will be added following publication.

## Contact

**Dr Bushra Abu-Helil**
BIOME9 Limited
AberInnovation
Aberystwyth Innovation and Enterprise Campus
Gogerddan Campus
Aberystwyth University
Ceredigion, SY23 3EE, UK

**Email:** [bushra@biome9.com](mailto:bushra@biome9.com)
